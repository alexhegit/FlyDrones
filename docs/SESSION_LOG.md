# Session Log

按日期倒序记录每次会话的实测结果、结论和遗留事项。数据是这个项目的资产——
每次飞行、每个基准数字都写进来，后来者不用重跑。

---

## 2026-12-13 — 真机首飞 + MaleCNS 真脑构建与实测

**环境**：Mac M5 Max / 64GB / macOS，venv `.venv`，flydrones 0.1.0 (editable)。
飞行日志见 `runs/2026-12-13/`（12 个 CSV）。

### 1. 仿真四连飞（MiniFly 卡通脑，全 0 碰撞）

| 命令 | 日志 | 结果 |
|---|---|---|
| `demo`（脚本手势） | `sim_flight.csv` | 基线通过 |
| `demo --input camera`（自主） | `sim_camera.csv` | 0 碰撞 |
| `demo --input gesture`（MediaPipe） | `sim_gesture.csv` | 0 碰撞 |
| `demo --input both`（混合） | `sim_both.csv` / `sim_both2.csv` | 日志对比确认手部输入确实混入 |

### 2. 真机 Tello 飞行（3 次）

安全参数（`configs/tello.yaml`，首飞保守值，**飞完记得改回 0.5**）：
`max_throttle 0.3 / max_yaw 0.4 / max_forward 0.2 / max_alt_m 1.5`。

| 飞行 | 日志 | 结果 |
|---|---|---|
| 首飞 | `first_flight.csv` | 自动爬升到 0.80m 自动降落，电池 88% |
| 逃逸 1 | `escape_real.csv` | **DNp01 68–71 Hz，5 次逃逸事件**——逃逸反射真机验证成功 |
| 逃逸 2 | `escape_real2.csv` | 0 逃逸 |
| 逃逸 3 | `escape_real3.csv` | 爬到 1.00m；DNp01 单次 25Hz 被 100ms 记忆滤波滤掉 → 未触发 |

**结论**：逃逸反射（LPLC2+LC4→DNp01 巨纤维）在真硬件上成立。
**异常**：3 次里 2 次贴地（0.1–0.2m）——反复伸手打断了爬升建立，不是 bug 是操作问题。
**电池 41%，真机测试暂停，待充电。**

### 3. 逃逸反射仿真对照

`escape_test.csv`：DNp01 60 Hz，逃逸持续 14 tick = 0.70s，与配置 `duration_s: 0.7` 精确一致。

### 4. MaleCNS v1.0 真脑（166k 神经元）

```
download  → data/malecns_v1/（1.2GB：权重 1.0G + 注解 14M + 神经递质 41M，Janelia 公开桶）
build     → data/malecns_brain.npz
            166,700 神经元, 10,520,377 连接 (>=3 突触), 104,351,896 突触
            抑制性 59,262；构建峰值内存 ~6GB，耗时几分钟
```

**bench（M5 Max，numpy CPU 后端，dt=0.5ms）**：

```
2000ms 脑时间 / 2505ms 墙钟 → 0.80× 实时
放电 3.6M 次, 突触事件 480M 次
```

对照：2-vCPU 云主机 0.6×；M1 Pro CPU (flysim) 0.77×；M1 Pro GPU (flysim) 3.76×。
**结论：64GB 内存远不是瓶颈（运行 <2GB）；算力才是——要 >1× 必须 GPU 后端（ROADMAP 0.3）。**

### 5. 逐组探测（`inspect --hz 40`）——生物学自己涌现

- **T4c（场景上移）→ DNg02 最强（23.3 Hz），T4d（下移）最弱（8.3）**：爬升方向选择性正确
- **只有 LC4 能驱动 DNp03（4.0 Hz）**：looming 速度→急转的特异通路，与文献一致
- **DNp01 单组 40Hz 打不动（0 Hz）**：逃逸是高阈值保命反射，需 LPLC2+LC4 协同
- 真脑 vs 卡通脑：真脑巨纤维爆发更猛（峰值 400 vs 60 Hz），爬升更温和（DNg02 均值 6.7 vs 27.3 Hz）

### 6. 真脑飞仿真

- `malecns_demo.csv`（默认读出）：0 碰撞，t=13.5s ESCAPE，alt 0→1.40m
- `malecns_cal.csv`（校准读出 + HAL）：0 碰撞，alt 0→1.67m，yaw 更平衡（−0.11..+0.19 vs 旧 −0.07..+0.60）

### 7. HAL（平衡棒）修复 — `configs/malecns.yaml`

问题：MaleCNS 没有 "haltere" 类型名，`(?i)haltere` 匹配 0 神经元，陀螺/偏航输入悬空。

本地注解表排查（21 万神经元，所有字符串列搜 'haltere' → 0 命中）后发现：
- haltere 是中胸（T3）背侧附肢，感觉神经走 **DMetaN**（entryNerve，439 神经元）
- 其中 75% 类型为 **`SApp`**（sensory appendage），rootSide L/R 分割正常（163/170）

改配置 `types: ["^SApp"]` 后：**HAL_L 219 / HAL_R 226**（原 0），出边 2552/2430 条。

**诚实的保留**：戳 HAL_L vs HAL_R 对 DNg02 左右差影响只差 ~1 Hz（侧化弱）——`^SApp` 混入
少量腿/翅感觉神经，且 haltere→偏航经多跳中继。**要精确需构建时按 `entryNerve=DMetaN`
过滤（GroupSpec 目前只支持 type+side，需改代码）。**

### 8. `--core-hops 3` 核心提取 — 负面结果

166,700 → 158,702（只裁 4.8%），bench 0.80× → 0.82×。**无效**：16 个输入组铺满视觉系统，
3 跳内几乎全包。CPU 提速只能靠 GPU 后端，裁剪死路（除非砍输入组，会丢通路）。

### 9. 读出校准 — `readout_malecns.json`

`flydrones calibrate` 用 7 种视觉场景拟合（连接组和动力学不动，只拟合读出）：

| 轴 | R² | 主导权重 |
|---|---|---|
| throttle | **0.883** | DNg02_L 0.028（爬升读出干净） |
| yaw | 0.488 | DNg02_L(+)/R(−) 差分（天然噪声大） |

校准场景本身再次验证生物学：上移 DNg02 33–35Hz、下移 0Hz、左侧 looming 只驱动左侧
DNp01 355Hz（单侧逃逸）。

### 遗留事项

- [ ] `configs/tello.yaml` 首飞保守值 → 飞完改回 0.5（注释里写了）
- [ ] 真机换 MaleCNS 真脑飞（等电池充电；需 GPU 或接受 0.8× 慢飞）
- [ ] HAL 精确化：build 时按 `entryNerve=DMetaN` 过滤（改 `GroupSpec` 支持任意注解列）
- [ ] GPU 后端（ROADMAP 0.3）——CPU numpy 到顶 0.80×，flysim 证明 Metal 可 3.76×
- [ ] `readout_malecns.json` 未入 git（`readout*.json` 被 ignore）——重生成：`flydrones calibrate --config configs/malecns.yaml --brain data/malecns_brain.npz --out readout_malecns.json`

### 关键命令速查

```bash
.venv/bin/flydrones download malecns --dir data/malecns_v1
.venv/bin/flydrones build-brain --config configs/malecns.yaml --data-dir data/malecns_v1 \
    --min-synapses 3 --out data/malecns_brain.npz
.venv/bin/flydrones bench --config configs/malecns.yaml --brain data/malecns_brain.npz --ms 2000
.venv/bin/flydrones inspect --brain data/malecns_brain.npz --hz 40
.venv/bin/flydrones calibrate --config configs/malecns.yaml --brain data/malecns_brain.npz \
    --out readout_malecns.json
.venv/bin/flydrones demo --config configs/malecns.yaml --brain data/malecns_brain.npz \
    --seconds 30 --live --log run.csv
```
