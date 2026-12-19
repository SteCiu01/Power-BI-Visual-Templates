# Power BI Visual Templates

![Power BI Visual Templates: multi-tier column, integrated variance column, variance lines, and integrated variance bar charts](assets/visual-templates-cover.png)

[![Latest Release](https://img.shields.io/badge/version-1.0.0-blue)](https://github.com/SteCiu01/Power-BI-Visual-Templates/releases)

Reusable, parameter-driven visual templates built on native Power BI visuals with visual calculations.

These templates encapsulate business logic at the visual layer, making them easy to copy-paste across reports with minimal setup.

**What's included:** Each template page contains the .pbix file ready to copy-paste and step-by-step setup instructions.

---

## Choosing the Right Template

### Standard vs. DL-Compatible Templates

Both variants use native Power BI visuals. Choose the one that best fits how you want to configure the visual. Your semantic model’s storage mode alone doesn’t determine which variant to use.

**Standard** — Choose this for more control through model measures.

**DL-Compatible** — Choose this for fewer model-measure dependencies, more settings on the visual itself, and dedicated measures for formatting data labels.

#### Why Two Versions?

In my original tests, some measure references didn’t carry over when I copied visuals into reports connected to Direct Lake semantic models. I built the DL-Compatible variants with fewer measure dependencies so there would be fewer references to reconnect if that happened. This was specific to the reports I tested. You can also use these variants when all your references resolve correctly.

**DL-Compatible Templates** are designed with:
- Fewer measure dependencies = fewer references to reconnect, if needed
- More visual-level configuration = less measure editing required
- Slightly less configurable than Standard versions

**Standard Templates** offer:
- Full control via measures table
- Maximum flexibility through control measures
- Easier configuration (just amend measures)

---

## Template Library

### Column Charts

| Template | Description | Variant | Link |
| -------- | ----------- | ------------- | ---- |
| **IBCS Multi-tier Column Chart** | Three-layer analytical chart combining base values, absolute variance (Δ), and percentage variance (Δ%) in a single coordinated visual | Standard | [Link](https://github.com/SteCiu01/Power-BI-Visual-Templates/tree/main/IBCS%20Style%20Column%20Chart) |
| **IBCS Multi-tier Column Chart - DL Compatible** | Simplified three-layer chart with reduced measure dependencies | DL-Compatible | [Link](https://github.com/SteCiu01/Power-BI-Visual-Templates/tree/main/IBCS%20Style%20Column%20Chart%20DL%20Compatible) |
| **IBCS Multi-tier Column Chart - Only Δ %** | Two-layer analytical chart focused on relative performance: base values + percentage variance (Δ%) only | Standard | [Link](https://github.com/SteCiu01/Power-BI-Visual-Templates/tree/main/IBCS%20Style%20Column%20Chart%20Simplified) |
| **IBCS Integrated Variance Column Chart** | Two-layer chart with embedded absolute variance (Δ) integrated into the base layer, plus a separate percentage variance (Δ%) layer | Standard | [Link](https://github.com/SteCiu01/Power-BI-Visual-Templates/tree/main/IBCS%20Style%20Variance%20Column%20Chart) |
| **IBCS Integrated Variance Column Chart - DL Compatible** | Simplified two-layer integrated variance chart with reduced measure dependencies | DL-Compatible | [Link](https://github.com/SteCiu01/Power-BI-Visual-Templates/tree/main/IBCS%20Style%20Variance%20Column%20Chart%20DL%20Compatible) |

---

### Line Charts

| Template | Description | Variant | Link |
| -------- | ----------- | ------------- | ---- |
| **Variance Line Chart** | Analytical line chart combining actual values, reference baseline, and embedded variance indicators in a single visual | Standard | [Link](https://github.com/SteCiu01/Power-BI-Visual-Templates/tree/main/Variance%20Lines) |
| **Variance Line Chart - DL Compatible** | Simplified variance line chart with reduced measure dependencies | DL-Compatible | [Link](https://github.com/SteCiu01/Power-BI-Visual-Templates/tree/main/Variance%20Lines%20DL%20Compatible) |

---

### Bar Charts

| Template | Description | Variant | Link |
| -------- | ----------- | ------------- | ---- |
| **IBCS Integrated Variance Bar Chart - DL Compatible** | Ranked bar chart combining absolute values with embedded absolute variance (Δ vs SPLY) and a dedicated percentage variance (Δ%) comparison panel | DL-Compatible | [Link](https://github.com/SteCiu01/Power-BI-Visual-Templates/tree/main/IBCS%20Style%20Variance%20Bar%20Chart%20DL%20Compatible) |

---

## Contributing

Have a pattern to add or a correction to suggest? Open an issue or reach out on [LinkedIn](https://www.linkedin.com/in/stefano-ciurlia/)

---

## License

This project is licensed under the MIT License — see the [LICENSE](https://github.com/SteCiu01/Power-BI-Visual-Templates/blob/main/LICENSE) file for details.

---

## About This Repository

These resources have been developed through real-world implementations across various use cases. Each template represents a solved problem that was complex enough to warrant documentation and reuse.

The focus is on **practical, production-ready solutions** rather than theoretical examples — everything here has been used to solve actual business requirements in Power BI / Fabric environment.

---

**Repository Maintained by:** [Stefano Ciurlia](https://github.com/SteCiu01)
