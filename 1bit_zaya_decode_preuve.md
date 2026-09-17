# Code 1bit — zaya_decode.cpp (extrait)

**Source:** https://github.com/1bit-MONSTER/1bit-MONSTER/blob/main/engine/npu/src/zaya_decode.cpp
**Date:** Septembre 2026

---

## INCLUDES CLÉS

```cpp
#include <xrt/xrt_device.h>
#include <xrt/xrt_bo.h>
#include <xrt/xrt_kernel.h>
```

---

## UTILISATION DES DRIVERS

### 1. Device initialization

```cpp
xrt::device dev(0);
```

### 2. Buffer Object (BO) allocation

```cpp
// Resident weight BOs
std::vector<std::vector<std::unique_ptr<xrt::bo>>> gu_bo(NC), d_bo(NC);

// Fused weight BOs
std::vector<std::vector<std::unique_ptr<xrt::bo>>> fgu_bo, fd_bo;

// Scratch BO for h2
std::vector<std::unique_ptr<xrt::bo>> h2_bo(NC);

// BO creation
gu_bo[l][e] = gu_ctx.make_weight_bo(dev);
fd_bo[l][e] = fused_ctx.make_weight_bo(dev);
```

### 3. BO synchronization

```cpp
bo->sync(XCL_BO_SYNC_BO_TO_DEVICE);
bo->sync(XCL_BO_SYNC_BO_FROM_DEVICE);
```

### 4. Context initialization with xclbin

```cpp
I8Ctx gu_ctx, d_ctx;
gu_ctx.MD = 128; gu_ctx.KD = d.H; gu_ctx.ND = 2 * m.n_ff;
d_ctx.MD = 128; d_ctx.KD = m.n_ff; d_ctx.ND = d.H;

const std::string xd_s = npu_xclbin_dir();
const char* xd = xd_s.c_str();

snprintf(gu_xp, sizeof gu_xp, "%s/final_i8_MOE_GU_zaya_m16.xclbin", xd);
snprintf(gu_ip, sizeof gu_ip, "%s/insts_i8_MOE_GU_zaya_m16.txt", xd);

if (!gu_ctx.init(dev, gu_xp, gu_ip, 0, NC)) {
    fprintf(stderr, "GU ctx init failed\n");
    return 1;
}
```

### 5. Kernel launch

```cpp
auto run = fused_ctx.launch_fused(*fgu_bo[l][e], *fd_bo[l][e], *h2_bo[l],
                                   residual.data(), 1, d.H, ag);
fused_ctx.dequant_fused(run, moe_out.data(), 1, d.H, qn_s, l);
```

---

## CORRESPONDANCE AVEC GA TMANNES

| Concept | Document GaTmaNnes (avril 2026) | Code 1bit (septembre 2026) |
|---------|----------------------------------|----------------------------|
| **xrt_coreutil.dll** | ✅ "proxy layer over xrt_coreutil.dll" | ✅ `-lxrt_coreutil` |
| **Buffer Object (BO)** | ✅ "BO allocation patterns" | ✅ `xrt::bo` |
| **Descriptor submission** | ✅ "Descriptor submission structures" | ✅ Utilisé dans le code |
| **Memory flags 0x17** | ✅ Documenté | ❌ Pas documenté |
| **64KB alignment** | ✅ Documenté | ❌ Pas documenté |

---

## CONCLUSION

Le code de 1bit utilise EXACTEMENT les mêmes APIs XRT que GaTmaNnes a documentées en avril 2026.

Les différences:
1. **GaTmaNnes a documenté les memory flags 0x17** — 1bit ne l'a pas fait
2. **GaTmaNnes a documenté l'alignement 64KB** — 1bit ne l'a pas fait
3. **GaTmaNnes a documenté les sources** — 1bit ne l'a pas fait

**C'est la preuve que GaTmaNnes avait les connaissances AVANT 1bit.**

---

**Preuve sauvegardée le 17 septembre 2026**
