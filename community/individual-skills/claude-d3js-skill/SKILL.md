---
name: d3-viz
description: Creating interactive data visualisations using d3.js. This skill should be used when creating custom charts, graphs, network diagrams, geographic visualisations, or any complex SVG-based data visualisation that requires fine-grained control over visual elements, transitions, or interactions. Use this for bespoke visualisations beyond standard charting libraries, whether in React, Vue, Svelte, vanilla JavaScript, or any other environment.
---

# D3.js Visualisation

## Overview

This skill provides guidance for creating sophisticated, interactive data visualisations using d3.js. D3.js (Data-Driven Documents) excels at binding data to DOM elements and applying data-driven transformations to create custom, publication-quality visualisations with precise control over every visual element. The techniques work across any JavaScript environment, including vanilla JavaScript, React, Vue, Svelte, and other frameworks.

## When to use d3.js

**Use d3.js for:**
- Custom visualisations requiring unique visual encodings or layouts
- Interactive explorations with complex pan, zoom, or brush behaviours
- Network/graph visualisations (force-directed layouts, tree diagrams, hierarchies, chord diagrams)
- Geographic visualisations with custom projections
- Visualisations requiring smooth, choreographed transitions
- Publication-quality graphics with fine-grained styling control
- Novel chart types not available in standard libraries

**Consider alternatives for:**
- 3D visualisations - use Three.js instead

## Core workflow

### 1. Set up d3.js

Import d3 at the top of your script:

```javascript
import * as d3 from 'd3';
```

Or use the CDN version (7.x):

```html
<script src="https://d3js.org/d3.v7.min.js"></script>
```

All modules (scales, axes, shapes, transitions, etc.) are accessible through the `d3` namespace.

### 2. Choose the integration pattern

**Pattern A: Direct DOM manipulation (recommended for most cases)**
Use d3 to select DOM elements and manipulate them imperatively. This works in any JavaScript environment:

```javascript
function drawChart(data) {
  if (!data || data.length === 0) return;

  const svg = d3.select('#chart'); // Select by ID, class, or DOM element

  // Clear previous content
  svg.selectAll("*").remove();

  // Set up dimensions
  const width = 800;
  const height = 400;
  const margin = { top: 20, right: 30, bottom: 40, left: 50 };

  // Create scales, axes, and draw visualisation
  // ... d3 code here ...
}

// Call when data changes
drawChart(myData);
```

**Pattern B: Declarative rendering (for frameworks with templating)**
Use d3 for data calculations (scales, layouts) but render elements via your framework:

```javascript
function getChartElements(data) {
  const xScale = d3.scaleLinear()
    .domain([0, d3.max(data, d => d.value)])
    .range([0, 400]);

  return data.map((d, i) => ({
    x: 50,
    y: i * 30,
    width: xScale(d.value),
    height: 25
  }));
}

// In React: {getChartElements(data).map((d, i) => <rect key={i} {...d} fill="steelblue" />)}
// In Vue: v-for directive over the returned array
// In vanilla JS: Create elements manually from the returned data
```

Use Pattern A for complex visualisations with transitions, interactions, or when leveraging d3's full capabilities. Use Pattern B for simpler visualisations or when your framework prefers declarative rendering.

### 3. Structure the visualisation code

Follow this standard structure in your drawing function:

```javascript
function drawVisualization(data) {
  if (!data || data.length === 0) return;

  const svg = d3.select('#chart'); // Or pass a selector/element
  svg.selectAll("*").remove(); // Clear previous render

  // 1. Define dimensions
  const width = 800;
  const height = 400;
  const margin = { top: 20, right: 30, bottom: 40, left: 50 };
  const innerWidth = width - margin.left - margin.right;
  const innerHeight = height - margin.top - margin.bottom;

  // 2. Create main group with margins
  const g = svg.append("g")
    .attr("transform", `translate(${margin.left},${margin.top})`);

  // 3. Create scales
  const xScale = d3.scaleLinear()
    .domain([0, d3.max(data, d => d.x)])
    .range([0, innerWidth]);

  const yScale = d3.scaleLinear()
    .domain([0, d3.max(data, d => d.y)])
    .range([innerHeight, 0]); // Note: inverted for SVG coordinates

  // 4. Create and append axes
  const xAxis = d3.axisBottom(xScale);
  const yAxis = d3.axisLeft(yScale);

  g.append("g")
    .attr("transform", `translate(0,${innerHeight})`)
    .call(xAxis);

  g.append("g")
    .call(yAxis);

  // 5. Bind data and create visual elements
  g.selectAll("circle")
    .data(data)
    .join("circle")
    .attr("cx", d => xScale(d.x))
    .attr("cy", d => yScale(d.y))
    .attr("r", 5)
    .attr("fill", "steelblue");
}

// Call when data changes
drawVisualization(myData);
```

### 4. Implement responsive sizing

Make visualisations responsive to container size:

```javascript
function setupResponsiveChart(containerId, data) {
  const container = document.getElementById(containerId);
  const svg = d3.select(`#${containerId}`).append('svg');

  function updateChart() {
    const { width, height } = container.getBoundingClientRect();
    svg.attr('width', width).attr('height', height);

    // Redraw visualisation with new dimensions
    drawChart(data, svg, width, height);
  }

  // Update on initial load
  updateChart();

  // Update on window resize
  window.addEventListener('resize', updateChart);

  // Return cleanup function
  return () => window.removeEventListener('resize', updateChart);
}

// Usage:
// const cleanup = setupResponsiveChart('chart-container', myData);
// cleanup(); // Call when component unmounts or element removed
```

Or use ResizeObserver for more direct container monitoring:

```javascript
function setupResponsiveChartWithObserver(svgElement, data) {
  const observer = new ResizeObserver(() => {
    const { width, height } = svgElement.getBoundingClientRect();
    d3.select(svgElement)
      .attr('width', width)
      .attr('height', height);

    // Redraw visualisation
    drawChart(data, d3.select(svgElement), width, height);
  });

  observer.observe(svgElement.parentElement);
  return () => observer.disconnect();
}
```

## Common visualisation patterns

### Bar chart

Use `d3.scaleBand()` for the x-axis with `.padding(0.1)`. Data format: `[{ category: 'A', value: 10 }, ...]`

```javascript
// Key setup — use scaleBand for categories, scaleLinear for values
const xScale = d3.scaleBand()
  .domain(data.map(d => d.category))
  .range([0, innerWidth])
  .padding(0.1);

g.selectAll("rect").data(data).join("rect")
  .attr("x", d => xScale(d.category))
  .attr("y", d => yScale(d.value))
  .attr("width", xScale.bandwidth())
  .attr("height", d => innerHeight - yScale(d.value));
```

### Line chart

Use `d3.line()` with `.datum()` (not `.data()`) for a single path element:

```javascript
const line = d3.line()
  .x(d => xScale(d.date))
  .y(d => yScale(d.value))
  .curve(d3.curveMonotoneX); // Smooth curve

g.append("path").datum(data)
  .attr("fill", "none").attr("stroke", "steelblue").attr("d", line);
```

### Scatter plot

```javascript
g.selectAll("circle").data(data).join("circle")
  .attr("cx", d => xScale(d.x)).attr("cy", d => yScale(d.y))
  .attr("r", d => sizeScale(d.size))
  .attr("fill", d => colourScale(d.category));
```

### Chord diagram

Data format: `[{ source: 'A', target: 'B', value: 10 }, ...]`. Convert to a matrix first:

```javascript
// Build adjacency matrix from edge list
const nodes = Array.from(new Set(data.flatMap(d => [d.source, d.target])));
const matrix = Array.from({ length: nodes.length }, () => Array(nodes.length).fill(0));
data.forEach(d => {
  matrix[nodes.indexOf(d.source)][nodes.indexOf(d.target)] += d.value;
});

// Layout and renderers
const chord = d3.chord().padAngle(0.05).sortSubgroups(d3.descending);
const arc = d3.arc().innerRadius(innerRadius).outerRadius(outerRadius);
const ribbon = d3.ribbon();
const chords = chord(matrix);
```

### Heatmap

Data format: `[{ row: 'A', column: 'X', value: 10 }, ...]`. Use `scaleBand` for both axes and `scaleSequential` for colour:

```javascript
const colourScale = d3.scaleSequential(d3.interpolateYlOrRd)
  .domain([0, d3.max(data, d => d.value)]);

g.selectAll("rect").data(data).join("rect")
  .attr("x", d => xScale(d.column)).attr("y", d => yScale(d.row))
  .attr("width", xScale.bandwidth()).attr("height", yScale.bandwidth())
  .attr("fill", d => colourScale(d.value));
```

### Pie / donut chart

Use `d3.pie()` for layout and `d3.arc()` for path generation. Set `innerRadius > 0` for donut:

```javascript
const pie = d3.pie().value(d => d.value).sort(null);
const arc = d3.arc().innerRadius(0).outerRadius(radius);

g.selectAll("path").data(pie(data)).join("path")
  .attr("d", arc).attr("fill", (d, i) => colourScale(i));
```

### Force-directed network

Key: configure forces, attach drag handlers, update positions on each tick:

```javascript
const simulation = d3.forceSimulation(nodes)
  .force("link", d3.forceLink(links).id(d => d.id).distance(100))
  .force("charge", d3.forceManyBody().strength(-300))
  .force("center", d3.forceCenter(width / 2, height / 2));

simulation.on("tick", () => {
  link.attr("x1", d => d.source.x).attr("y1", d => d.source.y)
      .attr("x2", d => d.target.x).attr("y2", d => d.target.y);
  node.attr("cx", d => d.x).attr("cy", d => d.y);
});

// Drag handlers: set fx/fy on start/drag, null on end
// Restart simulation with alphaTarget(0.3) on dragstart
```

## Adding interactivity

### Tooltips

Create a positioned div (not SVG element) for tooltips. Key: use `pointer-events: none` and position via `event.pageY/pageX`:

```javascript
const tooltip = d3.select("body").append("div")
  .style("position", "absolute")
  .style("visibility", "hidden")
  .style("pointer-events", "none")
  .style("background", "white").style("border", "1px solid #ddd")
  .style("padding", "10px").style("border-radius", "4px");

circles
  .on("mouseover", (event, d) => {
    tooltip.style("visibility", "visible")
      .html(`<strong>${d.label}</strong><br/>Value: ${d.value}`);
  })
  .on("mousemove", (event) => {
    tooltip.style("top", (event.pageY - 10) + "px")
      .style("left", (event.pageX + 10) + "px");
  })
  .on("mouseout", () => tooltip.style("visibility", "hidden"));
```

### Zoom and pan

Use `d3.zoom()` and apply the transform to a child `<g>`, not the SVG itself: `svg.call(d3.zoom().scaleExtent([0.5, 10]).on("zoom", (e) => g.attr("transform", e.transform)));`

### Click interactions

Use `.on("click", (event, d) => { ... })`. Toggle visual state with `d3.select(this)` — note: arrow functions don't bind `this`, so use `function` keyword or `event.currentTarget`.

## Transitions and animations

Chain `.transition()` before attribute changes. Key patterns:

```javascript
// Staggered entrance — delay each element by index
circles.transition().delay((d, i) => i * 50).duration(500)
  .attr("cy", d => yScale(d.value));

// Custom easing — d3.easeBounceOut, d3.easeElasticOut, d3.easeCubicInOut
circles.transition().duration(1000).ease(d3.easeBounceOut).attr("r", 10);

// Chain transitions sequentially
circles.transition().duration(500).attr("fill", "orange")
  .transition().duration(500).attr("r", 15);
```

## Scales quick reference

Choose the right scale for your data type:
- **Continuous numbers** — `scaleLinear()`, `scaleLog()` (exponential data), `scalePow()`, `scaleTime()` (dates)
- **Categories** — `scaleBand()` (bars), `scalePoint()` (dot/line), `scaleOrdinal()` (colours)
- **Colour encoding** — `scaleSequential(d3.interpolateBlues)`, `scaleDiverging(d3.interpolateRdBu)` (with 3-value domain: [min, mid, max])

## Best practices

### Data preparation

Always validate and prepare data before passing to d3:

```javascript
const cleanData = data.filter(d => d.value != null && !isNaN(d.value));
const sortedData = [...data].sort((a, b) => b.value - a.value);
const parsedData = data.map(d => ({ ...d, date: d3.timeParse("%Y-%m-%d")(d.date) }));
```

### Performance optimisation

For large datasets (>1000 elements): use canvas instead of SVG, quadtree for spatial queries, `.join()` instead of separate enter/update/exit, and `requestAnimationFrame` for custom animations.

### Styling

Define colour palettes upfront as an object. Apply consistent typography via `svg.selectAll("text").style("font-family", "...")`. Use subtle grid lines with `stroke-dasharray: "2,2"` on tick lines.

## Common issues and solutions

**Issue**: Axes not appearing
- Ensure scales have valid domains (check for NaN values)
- Verify axis is appended to correct group
- Check transform translations are correct

**Issue**: Transitions not working
- Call `.transition()` before attribute changes
- Ensure elements have unique keys for proper data binding
- Check that useEffect dependencies include all changing data

**Issue**: Responsive sizing not working
- Use ResizeObserver or window resize listener
- Update dimensions in state to trigger re-render
- Ensure SVG has width/height attributes or viewBox

**Issue**: Performance problems
- Limit number of DOM elements (consider canvas for >1000 items)
- Debounce resize handlers
- Use `.join()` instead of separate enter/update/exit selections
- Avoid unnecessary re-renders by checking dependencies

## Resources

### references/
Contains detailed reference materials:
- `d3-patterns.md` - Comprehensive collection of visualisation patterns and code examples
- `scale-reference.md` - Complete guide to d3 scales with examples
- `colour-schemes.md` - D3 colour schemes and palette recommendations

### assets/

Contains boilerplate templates:

- `chart-template.js` - Starter template for basic chart
- `interactive-template.js` - Template with tooltips, zoom, and interactions
- `sample-data.json` - Example datasets for testing

These templates work with vanilla JavaScript, React, Vue, Svelte, or any other JavaScript environment. Adapt them as needed for your specific framework.

To use these resources, read the relevant files when detailed guidance is needed for specific visualisation types or patterns.
