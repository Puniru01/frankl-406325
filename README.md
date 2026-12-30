# A frequency bound above 0.406325 for union-closed families

**Puniru**

[English proof (PDF)](note.pdf) · [Verification files (ZIP)](https://github.com/Puniru01/frankl-406325/raw/refs/heads/main/certificate.zip)

Every finite union-closed family $\mathcal F$ containing a nonempty set has maximum element frequency

$$
p_*(\mathcal F)=\max_{x\in\bigcup\mathcal F}\frac{|\{A\in\mathcal F:x\in A\}|}{|\mathcal F|}
>\frac{12531063}{30839980}=0.4063252635053589\ldots
$$

The inequality is strict for each family. The infimum over all such families is at least the displayed fraction. Frankl's conjecture asks for $1/2$. The proof uses conditional resampling, shifting and computer-assisted entropy comparisons. The [earlier bound](https://github.com/Puniru01/frankl-4042) has a separate proof and certificate.

## 中文说明

对于任意含有非空成员的有限并闭集族，至少有一个元素在全体成员中出现的比例严格大于 $12531063/30839980$，即约 $40.63252635\%$。因此，所有这类并闭集族的最高元素频率的下确界至少为上述分数。Frankl 猜想所要求的下界为 $1/2$。

[英文证明](note.pdf) 给出从条件重采样、移位到有限不等式的推导。[核验压缩包](https://github.com/Puniru01/frankl-406325/raw/refs/heads/main/certificate.zip) 包含本次证明使用的程序和数据。此前的 [0.4042 版本](https://github.com/Puniru01/frankl-4042) 保持独立。

## Verification / 核验

Use Python 3.10+ and a C++17 compiler with `__int128` available as `c++` on a Unix-like system. Keep assertions enabled. Extract the ZIP and run the following commands from its root. Section 13 of the proof describes the tests. The full replay is computationally intensive.

在类 Unix 系统上使用 Python 3.10 或更高版本，以及支持 `__int128` 的 C++17 编译器，命令名为 `c++`。保留断言，解压后在压缩包根目录执行以下命令。完整核验计算量较大，各项检查见正文第 13 节。

```sh
cd research/work/E1-open-exploration/next
python3 -I -B -S checks/angle.py
python3 -I -B -S checks/replay406325.py --extra
```

SHA-256 · `certificate.zip`

```text
355c153c757cf3a8cc6ceb23a5106866a2b5b025ce758c2cbc8c1117bbbf88fd
```

