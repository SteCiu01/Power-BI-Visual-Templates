# IBCS Multi-tier Column Chart 

Layered IBCS analytical column chart combining absolute values, absolute variance (Δ), and relative variance (Δ%) in a single coordinated visual.

#### Over Time

<img width="100%" alt="Multi-tier column chart over time" src="https://github.com/user-attachments/assets/24aa62aa-1f3a-415a-b4ec-0af5b2b55c19" />

#### Categories

<img width="100%" alt="Multi-tier column chart by category" src="https://github.com/user-attachments/assets/276a8442-08ea-439f-9879-9d86d1ff7b7d" />

### Functionalities

This template allows you to visualize multiple measures within a single chart and seamlessly switch between them. It also supports drill-up and drill-down interactions across the hierarchy defined on the X-axis.

The template can be used for both:

- Time-based analyses, such as Year–Quarter–Month hierarchies
- Categorical analyses, such as Category-Product hierarchies

This makes it suitable for a wide range of analytical scenarios while maintaining a consistent IBCS-style visual design.

### How to use it

**⚙️ Step 1: download the template in pbix**

[📥 Download Here](https://github.com/SteCiu01/Power-BI-Visual-Templates/raw/refs/heads/main/IBCS%20Style%20Column%20Chart/Files/IBCS%20Multi-tier%20Column%20Chart.pbix)

**⚙️ Step 2: Create the measures selector (parameter) table**

Create a calculated table in your model that will act as a measure selector parameter, using the following DAX code:

```
IBCS-Column-Chart-Measures-Selector =
DATATABLE (
    "Measure", STRING,
    "Order", INTEGER,
    {
        { "Total Sales ($)", 0 },
        { "Total Qty Sold", 1 }
    }
)
```
Guidelines
- Use user-friendly names for the measures
- For example, if your actual measure is called [tot_sales_usd], expose it as "Total Sales ($)"
- Create as many rows as the measures you need to use in this visual

Assign an explicit order, following the same concept as field parameters, to control how measures appear in the selector.

Single-measure note:

Even if you only need to visualize a single measure, it is recommended to create this table anyway. This approach ensures future scalability, allowing you to add more measures later without changing the visual logic.

Single-measure example:

```
IBCS-Column-Chart-Measures-Selector =
DATATABLE (
    "Measure", STRING,
    "Order", INTEGER,
    {
        { "Total Sales ($)", 0 }
    }
)
```

**⚙️ Step 3: Create the measures [Actual] and [SPLY] that needs to be amended**

**⚠ IMPORTANT**

In an editable destination model, update the sample table and measure references to match your model. In DAX Query View, select **Update model: Add new measure** above each new definition, or review the changes and select **Update model with changes** to apply them together. The second option can also overwrite existing measures.

**Run** only executes a query; it does not save any measures. If you want to test the definitions as a query, add an `EVALUATE` statement. You can also use **New measure** to create each measure individually, using only `Measure name = expression`.

💡 Pro Tip: at this stage you can rename the table and the fields used in the x-axis in the template (e.g., calendar table and its column names), as they are named in your model. This helps in faster synch later. 

In case you don't rename the x-axis fields, you will just need to substitute the x-axis fields with your fields.

```
DEFINE

// Metrics Measures to modify, see guidelines

    MEASURE 'MeasuresTable'[Actual] = SWITCH(
    TRUE(),
    SELECTEDVALUE('IBCS-Column-Chart-Measures-Selector'[Order]) = 0, [Total Sales $],
    SELECTEDVALUE('IBCS-Column-Chart-Measures-Selector'[Order]) = 1, [Total Sales Qty]
)
    MEASURE 'MeasuresTable'[SPLY] = SWITCH(
    TRUE(),
    SELECTEDVALUE('IBCS-Column-Chart-Measures-Selector'[Order]) = 0, [SPLY Sales $],
    SELECTEDVALUE('IBCS-Column-Chart-Measures-Selector'[Order]) = 1, [SPLY Sales Qty]
)
```
Guidelines
- These measures are based on the parameter table we created earlier.
- The structure is set so that when the parameter is used in a slicer, the correct measure is displayed based on the selection.
- In our template we set in the parameter the possibility to switch between Total Sales ($) and Total Qty Sold, therefore for both metrics we need Actual and SPLY.
- Replace the 4 sample measures of the template ([Total Sales $], [Total Sales Qty], [SPLY Sales $], [SPLY Sales Qty]) with your measures that you have referenced in the parameter table.

Here you can see the column "Measure" of the parameter table used in the slicer for selecting what measure to display

<img width="380" height="385" alt="Metric selector slicer" src="https://github.com/user-attachments/assets/60e5da8b-3c1e-412d-a323-60e191a542cb" />

This slicer will allow you to switch between metrics (in the template example between Total Sales $ and Total Sales Qty), and for each metric see Actual vs. SPLY.

Single-measure note:

Even if you only need to visualize a single measure, it is recommended to create the measures this way anyway. This approach ensures future scalability, allowing you to add more measures later without changing the visual logic.

If you have only one measure you don't need the slicer as the selectedvalue returns your only measure.

Single-measure example

```
DEFINE

// Metrics Measures to modify, see guidelines

    MEASURE 'MeasuresTable'[Actual] = SWITCH(
    TRUE(),
    SELECTEDVALUE('IBCS-Column-Chart-Measures-Selector'[Order]) = 0, [Total Sales $]
)
    MEASURE 'MeasuresTable'[SPLY] = SWITCH(
    TRUE(),
    SELECTEDVALUE('IBCS-Column-Chart-Measures-Selector'[Order]) = 0, [SPLY Sales $]
)
```

**⚙️ Step 4: Format [Actual] and [SPLY]**

Since you can decide to move from $ to count and vice versa, by switching measures, we need to set up a dynamic formatting for both measures, based on whether the selected measure is a $ or a count.

<img width="1040" height="219" alt="Power BI measure formatting settings" src="https://github.com/user-attachments/assets/6ca589ea-2d66-48a4-b4d3-7b2a10f84177" />

In the measure formatting options, choose dynamic. This lets you write a conditional formatting for the measure, based on the type of measure you are calling using the parameter.

Here the FORMAT code for both [Actual] and [SPLY]:

```
SWITCH(
    TRUE(),
    SELECTEDVALUE('IBCS-Column-Chart-Measures-Selector'[Order]) = 0, "\$#,0;(\$#,0);\$#,0" ,
    SELECTEDVALUE('IBCS-Column-Chart-Measures-Selector'[Order]) = 1, "0"
)
```

Guidelines: considering what measure corresponds to Order 0, 1, or 2, etc.. in your measures selector, you need to adapt this code to your use case so that if Order = 0 is a currency and Order = 1 is a whole number, you amend the code accordingly.

Single-measure note:

You could set a standard formatting, although I advise you to set it up as above for scalability

**⚙️ Step 5: Create the Automatic measures**

Now you just need to create the measures below without changing them.

```
DEFINE

// Automatic measures that potentially don't need to be amended

    MEASURE 'MeasuresTable'[Δ % vs. SPLY] = DIVIDE (
	    [Actual] - [SPLY],
	    [SPLY]
	)
	MEASURE 'MeasuresTable'[Δ vs. SPLY] = [Actual] - [SPLY]

    MEASURE 'MeasuresTable'[IBCS_Column_Chart_Δ-%-grey-line-height] = 0.0000001 
    MEASURE 'MeasuresTable'[IBCS_Column_Chart_Δ-grey-line-height] = -3.5
    MEASURE 'MeasuresTable'[IBCS_Column_Chart_Secondary-Axis-Max] = 2
    MEASURE 'MeasuresTable'[IBCS_Column_Chart_Secondary-Axis-Min] = -8
    MEASURE 'MeasuresTable'[IBCS_Column_Chart_Max-y-axis-FullChart] = 6.5
	MEASURE 'MeasuresTable'[IBCS_Column_Chart_Title] = SELECTEDVALUE('IBCS-Column-Chart-Measures-Selector'[Measure]) & "‏‏‎ ‎‏‏‎ ‎‏‏‎ ‎" & "⬛ Actual vs. ⬜ SPLY"

	MEASURE 'MeasuresTable'[IBCS_Column_Chart_ColorTransparent] = "#FFFFFF00" -- Transparent color
    MEASURE 'MeasuresTable'[IBCS_Column_Chart_ColorLightBlack] = "#404040"   -- Actual bars (IBCS dark gray)
    MEASURE 'MeasuresTable'[IBCS_Column_Chart_ColorWhite] = "#FFFFFF"   -- Plain white
    MEASURE 'MeasuresTable'[IBCS_Column_Chart_ColorBlack] = "#000000"   -- Plain black (text / axes)
    MEASURE 'MeasuresTable'[IBCS_Column_Chart_ColorRed] = "#FF0000"   -- Bad variance
    MEASURE 'MeasuresTable'[IBCS_Column_Chart_ColorBlueGreen_CB] = "#008E96"   -- Good variance (red-green color blind safe)
    MEASURE 'MeasuresTable'[IBCS_Column_Chart_ColorLightGrey] = "#A6A6A6"   -- Previous year / second stack
```

Guidelines:
- Start to create these measures without changing name and/or content.
- They should be populated and ready for the next steps.

**Pro Tip:** Organise all the measures we made until now in this folder structure below

```
📁 SPLY Column Chart
|
├─ 📁 0. Control Chart Settings
│  ├─ IBCS_Column_Chart_Max-y-axis-FullChart
│  ├─ IBCS_Column_Chart_Secondary-Axis-Max
│  ├─ IBCS_Column_Chart_Secondary-Axis-Min
│  ├─ IBCS_Column_Chart_Title
│  ├─ IBCS_Column_Chart_Δ-%-grey-line-height
│  └─ IBCS_Column_Chart_Δ-grey-line-height
│
├─ 📁 0. Control Colors
│  ├─ IBCS_Column_Chart_ColorBlack
│  ├─ IBCS_Column_Chart_ColorBlueGreen_CB
│  ├─ IBCS_Column_Chart_ColorLightBlack
│  ├─ IBCS_Column_Chart_ColorLightGrey
│  ├─ IBCS_Column_Chart_ColorRed
│  ├─ IBCS_Column_Chart_ColorTransparent
│  └─ IBCS_Column_Chart_ColorWhite
│
├─ 📁 1. Metrics Automatic
│  ├─ Δ % vs. SPLY
│  └─ Δ vs. SPLY
│
└─ 📁 1. Metrics to Modify
   ├─ Actual
   └─ SPLY
```

**⚙️ Step 6: Bring in the Column Chart**

You need to go to the .pbix file you downloaded at the beginning, and copy and paste the column chart into your report.

All should work correctly. 

However, the colour of the columns and variances might be different depending on your theme. If you want to adjust them based on your theme, you need to manually play with the formatting for the following:
- Columns
- Lines
- Markers
- Error Bars

If you want to keep the IBCS style theme you can download it [at this link](https://github.com/SteCiu01/Power-BI-Visual-Templates/blob/main/IBCS%20Style%20Column%20Chart/Files/Theme_IBCS.json) and upload it in your report.

### Final Considerations and limitations

After completing the six steps, your IBCS-style column chart should be fully functional and ready for use across all your measures. 

This template offers maximum flexibility: you can control which measures appear on each report page by either hiding them from the slicer or selecting a single measure using the Measure column of the IBCS-Column-Chart-Measures-Selector as a visual-level filter. This is very important because if you have different topics in one model, you can build only one measure selector in the model and then, in each page you can decide what "allow" the users to see. Also, the measures selector might come handy also for other visuals.

You can also choose between time-based trends or Actual vs. SPLY comparisons for specific categories.

Replicating this template in your own report is quick: depending on the number of measures, it should take no more than 5–10 minutes. Once set up, the template ensures a consistent IBCS-style visual design while allowing seamless scalability for additional measures and future analyses.

The only limitations are: 

- The need to fine-tune the colors of the bars and variance indicators depending on your report theme, as color settings cannot be fully automated via the measure-based color logic. This can easily be corrected using the IBCS theme included with the template.
- Δ vs. SPLY labels do not support display units: Auto - there is the need to set manually thousands, millions, etc. - You can however replicate the Format Labels Measures and their usage, explained in the [IBCS Multi-tier Column Chart - Direct Lake Compatible](https://github.com/SteCiu01/Power-BI-Visual-Templates/tree/main/IBCS%20Style%20Column%20Chart%20DL%20Compatible). This offer maximum customization for what displayed in data labels. 

Please let me know in case of bugs and/or improvements, I am very open to have some cooperations.
