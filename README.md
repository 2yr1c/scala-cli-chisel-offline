# Offline Chisel Installation for Windows

## 包含内容

- `scala-cli.exe` - Scala CLI v1.12.4 (Windows x86_64)

## 使用方法

### 方式一：首次运行自动缓存（推荐）

1. 将本目录复制到 Windows 电脑上
2. 确保电脑能联网一次（只需这一次）
3. 运行以下命令触发依赖下载：

```powershell
.\scala-cli.exe run https://github.com/chipsalliance/chisel/releases/latest/download/chisel-example.scala
```

4. 之后即可离线使用

### 方式二：预缓存完整依赖（可选）

如果你需要完全离线安装，需要在有网的电脑上先跑一次 Chisel 项目：

```powershell
# 创建测试文件 test.scala
#> using scala 3.8.2
#> using dep org.chipsalliance::chisel:6.0.0

import chisel3._
import chisel3.stage.ChiselStage

class Hello extends Module {
  val io = IO(new Bundle { val out = Output(UInt(8.W)) })
  io.out := 1.U
}

object Main extends App {
  println(ChiselStage.emitVerilog(new Hello))
}
```

运行：
```powershell
.\scala-cli.exe run test.scala
```

缓存目录位于：`%LOCALAPPDATA%\scala-cli\cache\`

将该目录完整复制到离线电脑的相同位置即可。

## 版本信息

- scala-cli: 1.12.4
- Scala: 3.8.2
- Chisel: 6.0.0
