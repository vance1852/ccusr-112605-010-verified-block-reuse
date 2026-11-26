# 按物理范围核验介质清除与用途周转

`examples/` 保存合成设备清册、二进制样本和两次各自从清册起步的记录。文件内容通过同名 `.bin` 样本给出，清册的 `payloads` 提供这些样本文件的实际长度和 SHA-256，可区分原件字节与不同的设备传输记录。

## 本地资料约定

`examples/catalog.json` 的 `inventory` 为已知设备、数据和合同。事件采用 JSON Lines，`time` 是到达记录端的时钟，同一时刻保持行顺序，`kind` 区分来源。字节位置从零起，起止范围左闭右开。操作请求、受理和实际设备结果是不同的来源事实。

erase_unit 是默认清除的对齐范围，fine_unit 如提供仅在相关新用途允许时可用。erase_accept 表示收到指令，erase_observed 仅能证明回报中的范围和设备代次。替身的已清范围读为零，保留区仍为原始字节。move_observed 的 verified 表示接收端读取并验证了所提供的原始字节。withdraw_proof 命中一份旧凭据中的部分范围。设备重启可能留下旧观察在通信队列中。

## 检查及浏览

使用 Python 3.11 和标准库，在项目根目录运行。

```sh
python3 fixture_io.py examples/shift.jsonl
python3 fixture_io.py examples/comparison.jsonl
python3 -m unittest discover -s tests -v
```

读取工具检查样本完整性并原样显示对应事件。加 `--kind` 可只看一种记录。
