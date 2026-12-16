# 海外价格搜索技巧

> 涉外业务中查找海外商品/原材料价格的实战方法

---

## 一、核心技巧

### 关键词公式

```
[商品名] wholesale price per [unit] [year] [region]
```

**比搜"market price"有效得多**，因为：
- "wholesale"命中B2B批发价而非零售价
- "per kg/ton"命中具体单位价格
- 加年份避免搜到过时数据
- 加区域名缩小到目标市场

### 已验证的关键词

| 目标 | 关键词 |
|------|--------|
| 北美批发价 | `allulose wholesale price per kg 2026 North America` |
| 中国FOB价 | `allulose FOB China price supplier` |
| 欧洲到岸价 | `allulose price per kg Europe 2026 wholesale` |
| Alibaba国际站 | `allulose price Alibaba.com supplier` |
| 行业报告中的价格 | `allulose bulk price industry report 2026` |

### 效果对比

| 搜索方式 | 结果质量 |
|---------|---------|
| `allulose market` | 市场研究报告，只有规模预测，没有实际价格 ❌ |
| `allulose price` | 零售价为主，不适用于B2B |
| `allulose wholesale price per kg 2026 North America` | **IndexBox 等报告中的实际批发价 $6-9/kg** ✅ |

---

## 二、已验证的数据源

### IndexBox（最佳免费来源）
- `indexbox.io/store/` 各国家/地区的行业报告
- 免费提供摘要，包含具体批发价格区间
- 关键词：`site:indexbox.io [商品] price`

**示例数据（2026年阿洛酮糖）：**
| 地区 | 结晶粉末 | 液体糖浆 |
|------|:-------:|:--------:|
| 北美 | $6.00-9.00/kg | $4.00-6.50/kg |
| 墨西哥 | $5.50-8.00/kg | $3.50-5.00/kg |
| 波兰 | $12.00-18.00/kg | $6.00-10.00/kg |

### Alibaba.com
- 搜索 `site:alibaba.com [商品] price`
- 能看到FOB报价范围（如$4.21/kg起）

### Icon Foods 等行业博客
- `iconfoods.com` 等供应商博客常发布年度价格展望

---

## 三、搜索词构造速查

| 商品类型 | 最佳关键词模板 |
|---------|--------------|
| **大宗化工品** | `[chemical] price per ton [year] contract` |
| **食品原料** | `[ingredient] wholesale price per kg [year] [region]` |
| **工业品** | `[product] bulk price [year] FOB [country]` |
| **竞品报价** | `[company] [product] price list wholesale [year]` |

---

## 四、注意事项

1. **单位换算**：海外常用 $/kg 或 $/ton，注意区分
2. **价格类型**：FOB（离岸价）vs CIF（到岸价）vs 批发价 vs 零售价
3. **纯度/规格**：同一商品不同纯度价格差几倍，务必确认规格匹配
4. **时效性**：化工/原料价格波动快，认准当年数据
5. **Tavily vs Google**：Tavily直接搜API更快，但Google国际版结果更全（用Scrapling DynamicFetcher）
