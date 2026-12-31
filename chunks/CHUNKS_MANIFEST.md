# CHUNKS_MANIFEST · givegpt.rar · base64 分块（7 块）

**目标文件**：`givegpt.rar`，38115 字节，SHA-256 `499bba054696b09fab589ebc4e3d2dfe4df1540c7113b8f277bfb3149a3790d0`。
**拼法**：按 part01 → part07 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 50820 个字符的 base64 串；`base64.b64decode(...)` 后应为 38115 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `8ac235a230ba6ea5f54c095c06b95d506a9e3d09e1909db82f41ad7f50316f9f` | 6000 | `dca2d17519c04d9b72d9ea35eca23971a611eb37e6ee8286a7fa674d4e02638c` |
| `part02.txt` | 8000 | `9056825a47918cd582451fdfd76f332341bb669fde5e05c82fc117c787c30949` | 6000 | `d659eac5057808126b66d688b94c8548c858c3789c03167d8910889bda1e96f0` |
| `part03.txt` | 8000 | `37049446279ec82a385079c6e96fbde9f7864262145e1c43418c4286db9bc4bd` | 6000 | `aba86fa8bd7a0bcfe40dff85d0941aec7899267f65384a32935296487e3f4074` |
| `part04.txt` | 8000 | `dbd70df9395c82c03d3995089a615ec2e2a108a08c74190b4ac90279b95c2403` | 6000 | `a90d413214598cfaf51c8146d2b61c274e080a45d53138004d073f55bb59129a` |
| `part05.txt` | 8000 | `b38ecafaa10e0944ff4ad64307349034397fef2a687b658caf410c134d408870` | 6000 | `41150f591ea2030e7de00a19e40c43038da30ec510a46dc7042bacfe5fc18661` |
| `part06.txt` | 8000 | `0f12f18fc8b568752507cb8df86377d599050364f9079be926468f4e21bb9ece` | 6000 | `f878b2a2039c5857cfd5182b2a05e86c7b4a679f494ec699613c97d41379150b` |
| `part07.txt` | 2820 | `6c7d22fad52e836971e8e0459a50f770f6eb943f96dc2387b785ac38d10b8fcc` | 2115 | `e43a5fe4711dcf59f921c753bdfbe702fa9aa46a075b3dd9e0ed1e61843f3448` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "8ac235a230ba6ea5f54c095c06b95d506a9e3d09e1909db82f41ad7f50316f9f", "decoded_bytes": 6000, "decoded_sha256": "dca2d17519c04d9b72d9ea35eca23971a611eb37e6ee8286a7fa674d4e02638c"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "9056825a47918cd582451fdfd76f332341bb669fde5e05c82fc117c787c30949", "decoded_bytes": 6000, "decoded_sha256": "d659eac5057808126b66d688b94c8548c858c3789c03167d8910889bda1e96f0"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "37049446279ec82a385079c6e96fbde9f7864262145e1c43418c4286db9bc4bd", "decoded_bytes": 6000, "decoded_sha256": "aba86fa8bd7a0bcfe40dff85d0941aec7899267f65384a32935296487e3f4074"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "dbd70df9395c82c03d3995089a615ec2e2a108a08c74190b4ac90279b95c2403", "decoded_bytes": 6000, "decoded_sha256": "a90d413214598cfaf51c8146d2b61c274e080a45d53138004d073f55bb59129a"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "b38ecafaa10e0944ff4ad64307349034397fef2a687b658caf410c134d408870", "decoded_bytes": 6000, "decoded_sha256": "41150f591ea2030e7de00a19e40c43038da30ec510a46dc7042bacfe5fc18661"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "0f12f18fc8b568752507cb8df86377d599050364f9079be926468f4e21bb9ece", "decoded_bytes": 6000, "decoded_sha256": "f878b2a2039c5857cfd5182b2a05e86c7b4a679f494ec699613c97d41379150b"}, {"part": "part07.txt", "chars": 2820, "text_sha256": "6c7d22fad52e836971e8e0459a50f770f6eb943f96dc2387b785ac38d10b8fcc", "decoded_bytes": 2115, "decoded_sha256": "e43a5fe4711dcf59f921c753bdfbe702fa9aa46a075b3dd9e0ed1e61843f3448"}]
```

