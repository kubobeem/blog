# Windowsで55 tok/s：StrataでQwen4 35Bがllama.cppの2.3倍

<!-- tags: LLM, GPU, Strata -->

同じ重み、同じ128Kコンテキスト、同じRTX 4060 8GBで比べた。Qwen4-35B-A3B（UD-Q4_K_XL）で、Strata 0.2.28が55.2 tok/s出た。llama.cppの2.3倍。

## 測った数字

| エンジン | decode | prefill | VRAM |
| --- | --- | --- | --- |
| llama.cpp (b13023) | 23.6 tok/s | 276 tok/s | 7852 MiB |
| llama.cpp + draft-mtp | 24.6 tok/s | — | 7799 MiB |
| Strata 0.2.28 | 55.2 tok/s | 798 tok/s | 6864 MiB |

decodeだけじゃなくprefillも2.9倍、VRAMは1GB近く少ない。速いのに軽い。

## エンジンログの内訳

```
prompt 44 tokens, 400 generated in 7246 ms (55.2 tok/s),
drafts accepted 217 of 278
decode expert cache hit rate: 54.8%
KV streaming: 99.61% of 283530 block reads hit VRAM
```

draftの受理率は217/278で78%。expertキャッシュのヒット率は54.8%。KVのブロック読み込みは99.61%がVRAMで当たってる。

## 勝ち筋は3つ

1. **MTP投機デコードの受理率78%**。llama.cppは既定だとMTPを読まない設定だった。draft-mtpを付けても24.6までしか伸びない。
2. **expertのLRUキャッシュ + PCIe/CPUの自動配分**（pcie_frac 0.15）。llama.cppの`--n-cpu-moe`みたいな固定割り当てじゃなく、トークンごとのルーティングに追従する分だけ無駄が少ない。
3. **KVの99.6%をVRAMに保持**。ここが一番効いてる気がする。

## 設定

そのまま保存済み。

```
strata launch --family qwen4-35b-a3b --model UD-Q4_K_XL --model-path "D:\ai\Qwen4-35B-A3B-UD-Q4_K_XL\UD-Q4_K_XL" --context 131072 --mtp on --port 8090 --no-tui --yes
```

再開は`strata launch --status`、停止は`strata launch --stop`。既に落としたGGUFをそのまま使うので追加DLはゼロ、必要だったのはエンジン613MBだけ。

## FreeTokenはロード中

GGUFの読み込み自体は成功した（qwen4_exp + MoE experts: gguf via ggml + PLE disk backend）。ただしWSLのpinned RAM上限15.7GiBに対し、expert banksが18.1GiB必要で停止。`--moe-cpu-layers auto`で再試行中。速度はまだ未検証。

CUDA_HOME不在でJITが止まったので、CUDA 13.1 toolkitをインストール中（Debian 13のNVIDIAリポジトリ）。

## KaiにQwen4対応を入れる意味はない

Kaiフォークの実態をupstreamとの差分で見た。Kaiは12/04時点のスナップショット。

|  | ファイル数 |
| --- | --- |
| Kai | 562 |
| upstream | 933 |

Kai固有は35ファイル（GGUFカーネル、Turing対応、GDN演算）。`qwen4_exp/gdn.py`、`gdn_reference.py`など。

Kaiに無いのは`qwen4_exp/gguf.py`と`qwen4_exp/mtp.py`。Qwen4のGGUF読み込みとMTPが未実装。upstreamには上記2つ + spec/（投機デコード基盤）15ファイルがある。

つまり「KaiにQwen4対応を入れる」= upstreamの`qwen4_exp/gguf.py` + `mtp.py` + `models/register.py`の登録を移植する作業。ただしupstream 0.2.4は既にQwen4 GGUFを読めた（MoE experts: gguf via ggml / PLE disk backendまで到達）。なので移植する意味がない。

ネイティブWindows移植もやる価値なし。PyPIのwheelはmanylinux_2_27_x86_64のみで、Windows wheelは存在しない。依存にtriton（platform_system=="Linux"）とtorch 2.14があり、TritonはWindows非対応（triton-windowsはflashlib 0.4.0の検証外）。さらにtvm_ffiのJITがninja + nvccで.cuをビルドする前提なので、Windows移植は「Tritonの代替 + ビルド系の再実装 + デーモンのfork/signal周り」で数日規模。WSL2で動く以上、やる価値はない。

## 未検証

- FreeTokenの実速度（CUDA導入後に測定）
- Strataの128K実埋め時の挙動

## 注意

数字は全部自分の環境での実測で、きれいなベンチマークじゃない。測り方も条件も一回きり。
