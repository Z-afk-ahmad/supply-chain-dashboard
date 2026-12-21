# Supply Chain Performance: interactive dashboard

**Live:** https://z-afk-ahmad.github.io/supply-chain-dashboard/

An interactive web version of my Power BI report on four years of US retail orders (9,994 order
lines). It shows why a business that sells $2.3M keeps only $286K, and how much it would recover
by capping discounts at 20%.

- Five pages: Overview, Where Profit Leaks, The People Behind the Numbers, Discount Discipline,
  Where the Money Goes
- Filters for year, region, category, segment and sales rep, applied to every page
- Drill down into the losses by any field, one level at a time
- Every figure is calculated in the browser from the order lines in `data.json`, using the same
  definitions as the DAX measures in the Power BI report

Built with plain HTML and JavaScript and [Apache ECharts](https://echarts.apache.org/). No build step.
