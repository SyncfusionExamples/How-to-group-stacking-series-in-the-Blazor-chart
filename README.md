# How to Group Stacking Series in Syncfusion Blazor Charts

## Overview

This sample demonstrates how to group stacked column series in Syncfusion [Blazor Charts](https://www.syncfusion.com/blazor-components/blazor-charts) using the `StackingGroup` property. Instead of rendering all stacking series in a single stacked column, the example organizes multiple stacking series into separate groups so that each category displays independent stacked column groups side by side.

The implementation uses four stacking column series bound to a shared data source. Two series are assigned to `Group1` and two series are assigned to `Group2`, allowing related data to be visually separated while preserving stacked value comparisons.

## Key Features

- Uses the `SfChart` component to render categorical chart data.
- Configures `ChartPrimaryXAxis` with `ValueType.Category`.
- Defines multiple `ChartSeries` elements within `ChartSeriesCollection`.
- Uses `ChartSeriesType.StackingColumn` to render stacked column series.
- Uses the `StackingGroup` property to create multiple independent stacked groups.
- Binds data through the `DataSource` property.
- Maps category values using `XName="X"`.
- Maps numeric values using `YName`.
- Demonstrates grouping series into:
  - `Group1`
  - `Group2`
- Uses a strongly typed `ChartData` model containing:
  - `X`
  - `YValue`
  - `YValue1`
  - `YValue2`
  - `YValue3`

## Prerequisites

- [Visual Studio 2022](https://visualstudio.microsoft.com/vs/) or [Visual Studio Code](https://code.visualstudio.com/)
- [.NET SDK](https://dotnet.microsoft.com/en-us/download/dotnet) compatible with the project's target framework

## How to Run the Project

**Visual Studio 2022**

1. Clone or download this repository.
2. Open the project file:

   `Grouping/Grouping.csproj`

3. Restore NuGet packages.
4. Build the project.
5. Run the application using `Ctrl+F5`.

**Visual Studio Code**

1. Clone or download this repository.
2. Open the repository folder in Visual Studio Code.
3. Open the integrated terminal.
4. Navigate to the project directory.

```bash
cd Grouping
dotnet restore
dotnet run
```

5. Open the local URL displayed in the console output.

## Project Structure

`Pages/Index.razor` - Demonstrates grouping stacked column series using the `StackingGroup` property and contains the sample data source.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Refer to the Syncfusion Chart documentation for stacking series and chart configuration: https://help.syncfusion.com/chart-sdk/blazor/charts/getting-started-with-web-app

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.