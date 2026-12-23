<script>
  import { scaleBand } from 'd3-scale';
  import { LineChart } from 'layerchart';

  const data = [
    { category: 'A', value: 80 },
    { category: 'B', value: 40 },
    { category: 'C', value: 60 },
  ];
</script>

<!-- A radial LineChart with the Voronoi tooltip and its default radius
     (Infinity). Each Voronoi cell gets a disabled <CircleClipPath r={Infinity}>,
     whose <clipPath> still contains <path d="M-Infinity,… aInfinity,Infinity …">.
     Open the browser console (Chromium) to see one error per cell. -->
<div style="width: 300px; height: 300px">
  <LineChart
    {data}
    x="category"
    xScale={scaleBand()}
    y="value"
    yDomain={[0, 100]}
    radial
    props={{ tooltip: { context: { mode: 'voronoi' } } }}
  />
</div>
