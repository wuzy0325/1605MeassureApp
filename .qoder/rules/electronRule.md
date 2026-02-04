---
trigger: always_on
---
# Electron（Vue3 + TypeScript）开发规则补充

## 一、总体架构原则

1. **进程角色划分**
   - **主进程（Main）**：只负责窗口管理、应用生命周期、菜单托盘、日志初始化、全局异常捕获、硬件进程/线程管理和 IPC 路由，不直接做耗时业务。
   - **渲染进程（Renderer / Vue3 UI）**：只负责 UI 展示、用户交互和轻量业务逻辑，不直接访问硬件，不进行耗时计算。
   - **预加载脚本（Preload）**：通过 `contextBridge` 暴露受控 API，屏蔽 Node 能力细节，统一权限控制与参数校验。
   - **硬件服务层（Node 服务）**：独立于 UI 的硬件通信模块，可使用：
     - `Worker Threads` 做计算与协议解析
     - 或 `child_process` / 独立进程做高可靠硬件服务

2. **多设备并行架构**
   - **设备实例隔离**：每种设备封装为独立类/服务，每个实例拥有独立状态机、缓冲区和日志前缀。
   - **通信线程/Worker 独立**：频繁 IO 或高吞吐设备采用独立 `Worker` 或消息队列，避免主进程阻塞。
   - **统一设备管理器**：
     - 使用工厂模式创建设备实例（按设备类型、端口号等参数）
     - 统一管理设备生命周期（初始化、重连、关闭）
     - 提供基于 ID 的设备访问与状态查询
   - **异步非阻塞**：硬件访问 API 全部采用 Promise/async 异步模式，禁止在主进程和渲染进程中使用同步阻塞 IO。

3. **IPC 通信规范**
   - 渲染进程不得直接使用 `ipcRenderer` 的任意通道，必须通过 `preload` 暴露的封装 API 调用。
   - IPC 通道按功能命名：`device/<type>/<action>`、`app/log/*` 等，禁止使用模糊通道。
   - 所有 IPC 请求：
     - 必须具备**请求 ID**，用于对应响应和超时控制
     - 具备**超时**与**错误码**，渲染进程必须处理错误分支
   - 大数据传输（波形、图像、连续采集）：
     - 使用二进制 Buffer + 分片传输 + 序号
     - 或共享内存/文件映射（如确有必要）减少拷贝

---

## 二、多硬件设备并行性能

1. **设备访问模型**
   - 每个硬件设备封装为：
     - `IDevice` 接口（连接、断开、发送命令、订阅数据）
     - 对应的实现类 `SerialDevice`、`TcpDevice` 等
   - 设备内部使用**异步队列**串行化命令，保证协议层有序，避免乱序导致硬件异常。

2. **并发控制**
   - 对 CPU 密集操作（数据解析、复杂算法）：
     - 使用 Node `worker_threads` 或独立进程，避免堵塞主进程事件循环。
   - 对 IO 密集操作（多串口/多网口）：
     - 使用事件驱动（如 `serialport`、`net` 模块），避免同步读写。
   - 使用**令牌桶/信号量**限制同时活跃设备数或高频命令数，防止设备/总线过载。

3. **采集与刷新频率设计**
   - 将**采集频率**和**UI刷新频率**解耦：
     - 采集线程可以高频采样，但向 UI 推送采用节流/汇总（例如 10ms 采样，100ms 推 UI）。
   - 为不同数据类型定义：
     - 实时波形：高频推送，使用增量数据
     - 状态类数据：低频推送，值变更时再通知（Observer 模式）

4. **背压与缓冲区**
   - 为每个设备数据通道设置**最大缓冲区大小**：
     - 超出时采取丢弃策略（如丢弃旧数据）或降采样策略，并记录 WARN 日志。
   - UI 无法及时消费数据时：
     - 提示用户当前为“高负载模式”
     - 自动降低刷新频率或采样频率

---

## 三、UI 刷新性能（Vue3）

1. **状态管理与响应式设计**
   - 使用轻量状态管理（如 Pinia），数据结构要扁平化，避免深层嵌套对象频繁变更引发大范围重渲染。
   - 高频更新数据：
     - 放入专用 store/模块，与其他 UI 状态分离，减少依赖组件数量。
     - 通过 `shallowRef`/`markRaw` 控制响应式粒度，避免大量对象深度监听。

2. **高频数据渲染优化**
   - 波形、表格等高频更新组件：
     - 使用虚拟列表 / Canvas 渲染，避免大量 DOM 操作。
     - 使用 `requestAnimationFrame` 统一绘制节奏。
     - 通过节流（如 30~60 FPS 上限）控制渲染频率。
   - 大数据展示：
     - 仅渲染视窗范围数据，滚动时动态加载。
     - 对于历史数据，使用分页/延迟加载策略。

3. **避免阻塞渲染**
   - 组件内避免复杂计算与数据解析，需放在：
     - Web Worker（渲染进程侧）
     - 或 Node Worker（主进程侧）完成后再传递结果。
   - 禁止在渲染进程使用同步 IPC（`ipcRenderer.sendSync`）、同步文件 IO、长时间循环。

4. **组件设计规范**
   - 单个组件职责单一，避免“万能大组件”。
   - 高频更新组件内部，使用 `v-memo` / `computed` 缓存计算结果，减少无效渲染。
   - 合理拆分为“容器组件（业务逻辑） + 展示组件（纯展示）”，展示组件优先做成函数式/无状态组件。

---

## 四、长期稳定运行设计（Electron 专项）

1. **内存管理与泄漏防控**
   - 严格管理以下资源：
     - IPC 监听器：组件销毁时必须移除监听。
     - `setInterval` / `setTimeout`：组件销毁和模块卸载时清理。
     - BrowserWindow / Tray / Menu：关闭时销毁并移除引用。
   - 定期监控：
     - 主进程与渲染进程内存使用（可定时调用 `process.getProcessMemoryInfo` 等记录日志）。
     - 当内存持续上涨超过阈值时，记录 ERROR 日志，必要时触发自动恢复策略（重建窗口/重启采集）。

2. **进程与线程管理**
   - 为每个 Worker/子进程统一管理：
     - 启动、心跳检测、异常退出事件监听。
     - 异常退出时按策略自动重启（需设置重启次数和时间窗口，防止重启风暴）。
   - 主进程在退出时：
     - 先通知所有硬件设备优雅关闭连接。
     - 等待 Worker/子进程正常退出（设定超时时间），超时则强制杀死。

3. **异常捕获与恢复**
   - 主进程：
     - 监听 `uncaughtException`、`unhandledRejection`，记录详细日志（堆栈、硬件状态、当前任务）。
     - 不在回调中直接 `app.exit()`，优先尝试局部恢复或重建子模块。
   - 渲染进程：
     - 使用 `window.onerror` / `unhandledrejection` 捕获 UI 异常，反馈用户并记录日志。
     - 对关键页面提供“刷新 UI”能力（重新挂载 Vue 应用），无需重启整个应用。

4. **配置化与远程控制**
   - 高风险参数（采集频率、缓冲区大小、重连间隔等）放入配置文件：
     - 启动时校验配置合法性（范围、类型）。
     - 支持热更新部分参数，应用更新前要做平滑过渡（如先降频再切换配置）。
   - 关键运行参数（当前连接设备数、平均采集频率、IPC吞吐等）定期写入监控日志文件，便于长期运行分析。

---

## 五、容错与错误处理

1. **硬件级容错**
   - 所有硬件操作必须设置超时：
     - 连接、命令发送、数据读取均有明确超时时间。
     - 超时后记录日志并触发重试/降级逻辑。
   - 实现**重连策略**：
     - 指数退避（如 1s, 2s, 4s, 8s...）避免频繁重连。
     - 限制最大重连次数或最大时间窗口，重连失败后进入“故障隔离”状态，不再影响其他设备。
   - 使用“断路器模式”：
     - 单设备连续失败达到阈值时短路，暂停访问一段时间。

2. **业务级错误与 UI 反馈**
   - IPC 返回结构统一为：
     - `success: boolean`
     - `errorCode: string`
     - `message: string`
     - `data: any`
   - UI 对返回值必须显式判断 `success`，异常信息以友好方式提示用户，并允许用户重试或忽略。
   - 对不可用的设备或功能，UI 必须显示清晰状态（例如“设备未连接”、“正在重连”、“已隔离”）。

3. **日志与追踪**
   - 日志分级：`DEBUG/INFO/WARN/ERROR`，对长期运行问题重点记录：
     - 设备连接/断开/重连
     - 超时与失败的命令
     - 内存异常、CPU 一段时间持续高负载
   - 设备日志独立文件记录（按设备 ID），便于问题定位。
   - 日志文件要有大小/时间轮转机制，避免长期运行时磁盘被打满。

---

## 六、示例性接口设计（TypeScript 示意）

// 设备通用接口
export interface IDevice {
    readonly id: string;
    readonly type: string;

    connect(): Promise<void>;
    disconnect(): Promise<void>;

    sendCommand(command: Buffer | string, options?: { timeoutMs?: number }): Promise<Buffer>;

    onData(listener: (data: Buffer) => void): void;
    offData(listener: (data: Buffer) => void): void;

    getStatus(): DeviceStatus;
}

export interface DeviceStatus {
    connected: boolean;
    lastError?: string;
    retryCount: number;
    lastActiveTime: number;
}

// 设备管理器示例
export interface IDeviceManager {
    createDevice(config: DeviceConfig): Promise<IDevice>;
    getDevice(id: string): IDevice | undefined;
    removeDevice(id: string): Promise<void>;
    listDevices(): DeviceStatus[];
}

export interface DeviceConfig {
    id: string;
    type: 'serial' | 'tcp' | 'usb' | string;
    // 具体连接参数...
}

> 以上规则适用于使用 Vue3 + Electron + TypeScript 实现多硬件设备并行测量场景，重点保障：**多设备并行性能**、**UI 刷新性能**、**长期稳定运行**与**高容错性**。在具体开发中，需与通用 `CodeRule.md` 规则一起执行。
