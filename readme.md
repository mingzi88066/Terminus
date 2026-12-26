# Terminus

Terminus 是一个基于苹果神经网络引擎（Apple Neural Engine, ANE）的 iOS 内核读写原语，支持 iOS 27.0 至 27.2.1。它通过精确的设备/系统版本配置（profile）来恢复 KASLR、准备所需的 ANE 模型，并提供串行化的内核缓冲区读写；已在 A13 至 A20 Pro、iPhone 11 至 iPhone Duo 上完成测试。iOS 26.x 与 iOS 18.x 不受此漏洞影响。

仓库中还包含一个 Demo，演示如何利用 Terminus 通过 RemoteCall 访问并与 SpringBoard 交互。

## ANE 解析器漏洞

ANE 模型把输入和输出描述为带编号的平面（plane）。截至 iOS 27.2.1，HWX 解析器直接信任每个 `PlanarMap` 通过属性 `0x581` 提供的 plane ID，尽管只有 0 到 3 是合法值。随后它把该数字用作临时栈表和堆表的索引。因此，一个远大于 3 的 ID 会让解析器读取或覆写这些表之外的 32 位数值。

Terminus 通过构造本身合法的 HWX 图，让这些错位写入变成有用的「向内核写入 0」和「向内核写入无符号最大值（0xFFFFFFFF）」，再结合常规的内核 copyout 路径，实现下述读写原语。

Apple 已在 iOS 27.3 beta 1（`24C5037i`）中修复该问题：在进入存在漏洞的代码之前拒绝大于 3 的 plane ID。

## 读写原语

Terminus 利用 ANE 操作重定向 `host_statistics64` 缓存以实现内核读取，并组合出内核写入。返回调用方之前，它会恢复受影响的缓存状态。H12 目标可以保持一个已确认的批量会话（acknowledged bulk session）以重复执行操作。公开 API 见 [krw.h](sources/krw/krw.h)。

对于 iPad mini（A17 Pro）`iPad16,1` 和 iPhone SE（第 2 代）`iPhone12,8`，在 build `24B156` 上，`krw_init` 会借助 ANE 建立一个 Unix socket，其接收队列由内核管理；随后 Terminus 等待 ANE 工作结束。之后的 `krw_kreadbuf` 和 `krw_kwritebuf` 调用无需再加载 ANE 模型即可使用该 socket。每次 socket 调用最多访问一个 16 KiB 内核页内的 8 字节。写入会校验已复制的字节，若某一步失败则尝试恢复原始字节。单次公开写入上限为 1 MiB，调用方必须提供已映射的内核地址。

针对这些目标，请使用 `ARCHS=arm64e` 编译。`RUN TESTS` 或 `--auto` 会执行一次内核读取、一次 8 字节写入与恢复、在 ANE 停止后再执行 128 次读取，最后调用 `krw_deinit`。反初始化会恢复 socket 队列，释放两个文件描述符并解除应用页的锁定。此前 5 次真机运行累计通过 50,000 次读取和 2,500 次写入-恢复循环，未报告操作或清理失败；这 5 次运行并不代表长期稳定性。iPhone SE 的 socket 路径使用的是在其精确 kernelcache 中已验证的地址，但仍需在 iPhone SE 真机上实际跑一次。

### 稳定载体（carrier）的工作原理

在 `krw_init` 期间，ANE 会定位应用的 socket，以及映射了同一物理内存的某个内核地址——该物理内存对应一个被锁定的 16 KiB 应用页。应用在该页上放置一个合成的 `mbuf` 头（socket 消息的元数据）。一次 ANE 写入把内核自有的接收队列尾指针指向这个头，随后 Terminus 停止 ANE。

对每一块数据，应用把该头的数据地址设为调用方提供的已映射内核地址：`recv(MSG_PEEK)` 从该地址最多复制 8 字节，`send` 向该地址最多复制 8 字节。写入后会回读校验，失败时尝试恢复。`krw_deinit` 会恢复队列、关闭 socket，并解锁和取消映射该内存页。

## Demo

`Demo` 包含一个基于 Terminus 构建的 SpringBoard 远程调用演示。它会安装一个动态悬浮层，在 Demo 退出后仍保持生效。当前路径支持 iOS 27.2.1（`24B156`）的 iPhone SE（第 2 代），以及 iOS 27.1（`24A94425`，`arm64e.x1`）的 iPhone Duo。

其余任何「机型 + build」组合都会在初始化前失败。如果运行结束后 `Documents/bulk_session.open` 仍残留，请重启设备后再重试。

## KASLR slide 恢复

Terminus 现在从已释放的内核栈页中恢复 KASLR slide。截断的 LZFSE `bvxn` 流会让沙盒内的压缩文件读取返回解压器尚未初始化的内存页。解析器会整理（groom）已释放的内核栈、识别栈帧链，并将其保存的返回地址与精确匹配的 kernelcache 进行投票比对。只有当最高票至少包含 12 个不同的返回地址、且票数达到第二名两倍时，才会公布 slide。

这是本仓库唯一的 KASLR 解析器。首次运行时，Terminus 通过内置的 `libgrabkernel2` 路径从 Apple 固件 CDN 下载当前机型/build 对应的 kernelcache，并缓存在应用的 Caches 目录下；也可使用随包附带的 `kernelcache.<profile>` 或 `kernelcache` 资源进行离线运行。无论哪种方式，解析器都会先校验内核 UUID（若 UUID 访问受限，则校验运行中的 `kern.version`），再依据 Terminus 精确的目标配置校验静态内核基址。

LZFSE 信息泄露已在 iOS 27.3 中修复。Terminus 支持的 27.0 至 27.2.1 各 build 仍在影响范围内；在已修复的版本上，触发条件不再返回内存页，解析会安全失败（fail closed）。

## 设备支持

支持绑定的是**精确的机型与系统 build**，而非仅仅一个 iOS 版本。适配一个新目标，需要推导其内核地址、scratch 与 copyout 布局、ANE 子类型与 plane 几何结构，然后移植原生 HWX 载体，并在真机上验证读取、写入与清理流程。推导记录保存在 [device_profiles](device_profiles/)，配套的配置与模型构建辅助工具位于 [tools](tools/)。

这些细节在同一版本的不同机型之间、以及同一机型的不同 build 之间都可能不同。模型准入方式也有差异：部分目标直接加载预编译载体，另一些则需要由编译器生成的克隆体。配置与模型均不假定可移植，未知的组合会在 ANE 初始化之前直接失败。

`iPhone19,2` / `24A446` 配置已在 iPhone 18 Pro 上通过运行时验证：其 `arm64e.x1` 内核布局、H18 载体 plane、scratch 窗口、标准内核读写验证以及已确认的批量会话，均在该精确 build 上通过校验。

## 致谢

- [0xjohnny](https://x.com/0xjohnny)：开发 ANE 内核漏洞利用。
- [@ecc521](https://x.com/ecc521)：已释放页 KASLR slide 解析器。
- [forcequit](https://x.com/forcequitOS)：RemoteCall 相关工作。
- [htrowii](https://x.com/htrowii)：为该漏洞利用提供支持的 ANE 研究。
- [weezerOSINT](https://x.com/weezerOSINT)：协调团队协作，并创建了用于高速逆向的 [Zword](https://github.com/sai2fast/zword)。

### 其他致谢

- [Alfie CG](https://github.com/alfiecg24) 的 [libgrabkernel2](https://github.com/alfiecg24/libgrabkernel2)：按精确 build 下载 kernelcache。
- opa334 的 [XPF](https://github.com/opa334/XPF)。
- wh1te4ever 的 [darksword-kexploit-fun](https://github.com/wh1te4ever/darksword-kexploit-fun)。
- opa334 的 [Dopamine](https://github.com/opa334/Dopamine)。
- Siguza 的 [libkrw](https://github.com/Siguza/libkrw)。

## 许可证

Terminus 采用 GNU General Public License 3.0 授权，但对 [Dopamine](https://github.com/opa334/Dopamine) 以及任何**开源、MIT 许可**的 Dopamine 衍生分支给予例外。
