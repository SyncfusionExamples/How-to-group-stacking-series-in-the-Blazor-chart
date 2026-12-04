# How to Group Stacking Series in Syncfusion Blazor Chart

## Overview

This sample demonstrates how to group stacked column series in Syncfusion [Blazor Chart](https://www.syncfusion.com/blazor-components/blazor-charts) using the `StackingGroup` property. Instead of rendering all stacking series in a single stacked column, the example organizes multiple stacking series into separate groups so that each category displays independent stacked column groups side by side.

The implementation uses four stacking column series bound to a shared data source. Two series are assigned to `Group1` and two series are assigned to `Group2`, allowing related data to be visually separated while preserving stacked value comparisons.

## Features

- **Stacking series grouping** - Demonstrates how to group multiple stacking series into distinct categories within a Blazor Chart.
- **Comparative visualization** - Enables side-by-side comparison of different stacked groups for improved data analysis.
- **Logical data organization** - Organizes related series into meaningful groups to present complex datasets more effectively.
- **Multi-group stacking support** - Displays multiple stacking groups within the same chart while maintaining clear visual separation.
- **Enhanced data interpretation** - Helps users understand relationships and contributions across grouped datasets.
- **Custom group configuration** - Demonstrates configuring stacking groups using series grouping properties.
- **Improved Chart readability** - Reduces visual complexity by structuring stacked data into organized groups.
- **Interactive data exploration** - Combines grouped stacking series with chart features such as tooltips, legends, and data labels.
- **Syncfusion Chart integration** - Showcases stacking group capabilities available in the Syncfusion Blazor Chart component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`Grouping.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `Grouping.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Code example

```cshtml

@using Syncfusion.Blazor.Charts

<SfChart>

    <ChartPrimaryXAxis ValueType="Syncfusion.Blazor.Charts.ValueType.Category"></ChartPrimaryXAxis>

    <ChartSeriesCollection>
        <ChartSeries DataSource="@DataSource" StackingGroup="Group1" XName="X" YName="YValue" Type="ChartSeriesType.StackingColumn">
        </ChartSeries>
        <ChartSeries DataSource="@DataSource" StackingGroup="Group1" XName="X" YName="YValue1" Type="ChartSeriesType.StackingColumn">
        </ChartSeries>
        <ChartSeries DataSource="@DataSource" StackingGroup="Group2" XName="X" YName="YValue2" Type="ChartSeriesType.StackingColumn">
        </ChartSeries>
        <ChartSeries DataSource="@DataSource" StackingGroup="Group2" XName="X" YName="YValue3" Type="ChartSeriesType.StackingColumn">
        </ChartSeries>
    </ChartSeriesCollection>

</SfChart>

@code {

    public class ChartData
    {
        public string X { get; set; }
        public double YValue { get; set; }
        public double YValue1 { get; set; }
        public double YValue2 { get; set; }
        public double YValue3 { get; set; }
    }

    public List<ChartData> DataSource = new List<ChartData>
    {
        new ChartData { X= "USA", YValue= 46, YValue1=56, YValue2=26,YValue3=50},
        new ChartData { X= "GBR", YValue= 27, YValue1=17, YValue2=37,YValue3=20},
        new ChartData { X= "CHN", YValue= 26, YValue1=36, YValue2=56,YValue3=26},
        new ChartData { X= "UK", YValue= 56,  YValue1=16, YValue2=36,YValue3=16},
        new ChartData { X= "AUS", YValue= 12, YValue1=46, YValue2=26,YValue3=20},
        new ChartData { X= "IND", YValue= 26, YValue1=16, YValue2=76,YValue3=25},
        new ChartData { X= "DEN", YValue= 26, YValue1=12, YValue2=42,YValue3=20},
        new ChartData { X= "MEX", YValue= 34, YValue1=32, YValue2=82,YValue3=35},
    };
}

```

The following screenshot illustrate the output of the above code snippet.

**Output:**

Figure 1:- Before Grouping

![](/before-grouping.png)

Figure 2:- After Grouping

![](/stacking-group.png)

## Conclusion

We hope you enjoyed learning how to group the Stacking series in Blazor Chart Component.

You can refer to our [Blazor Chart feature tour](https://www.syncfusion.com/blazor-components/blazor-charts) page to know about its other groundbreaking feature representations and [documentation](https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started), and how to quickly get started for configuration specifications. You can also explore our [Blazor Chart example](https://blazor.syncfusion.com/demos/chart/line?theme=fluent2) to understand how to create and manipulate data.

For current customers, you can check out our components from the [License and Downloads](https://www.syncfusion.com/sales/pricing?category=ui-components) page. If you are new to Syncfusion, you can try our 30-day [free trial](https://www.syncfusion.com/downloads/blazor) to check out our other controls.

If you have any queries or require clarifications, please let us know in the comments section below. You can also contact us through our [support forums](https://www.syncfusion.com/forums), [support portal](https://support.syncfusion.com/support/tickets/create), or [feedback portal](https://www.syncfusion.com/feedback/chart-sdk). We are always happy to assist you!
