# Animation snippets

Copy and paste animations inspired by [Animate.css](https://daneden.github.io/animate.css/)    
This example should help you get started with animations. You will need to tweak the values to match your svg content. 

## Fading Entrances
<details>
<summary>fadeIn</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 0
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 1
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>fadeInDown</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 0,
    "transform": "t0,-100"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 1,
    "transform": "t0,0"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>fadeInLeft</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 0,
    "transform": "t-100,0"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 1,
    "transform": "t0,0"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>fadeInRight</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 0,
    "transform": "t100,0"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 1,
    "transform": "t0,0"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>fadeInUp</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 0,
    "transform": "t0,100"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 1,
    "transform": "t0,0"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

## Fading Exits
<details>
<summary>fadeOut</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 1
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 0
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>fadeOutDown</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 1,
    "transform": "t0,0"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 0,
    "transform": "t0,100"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>fadeOutLeft</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 1,
    "transform": "t0,0"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 0,
    "transform": "t-100,0"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>fadeOutRight</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 1,
    "transform": "t0,0"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 0,
    "transform": "t100,0"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>fadeOutUp</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 1,
    "transform": "t0,0"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 0,
    "transform": "t0,-100"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

***

## Sliding Entrances

<details>
<summary>slideInUp</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "transform": "t0,100"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "transform": "t0,0"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>slideInDown</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "transform": "t0,-100"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "transform": "t0,0"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>slideInLeft</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "transform": "t-100,0"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "transform": "t0,0"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>slideInRight</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "transform": "t100,0"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "transform": "t0,0"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

## Sliding Exits

<details>
<summary>slideOutUp</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "transform": "t0,0"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "transform": "t0,-100"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>slideOutDown</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "transform": "t0,0"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "transform": "t0,100"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>slideOutLeft</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "transform": "t0,0"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "transform": "t-100,0"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

<details>
<summary>slideOutRight</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "transform": "t0,0"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "transform": "t100,0"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeinout</td></tr>
</table>
</details>

***

## Zoom Entrances

<details>
<summary>zoomIn</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 0,
    "transform": "s0.3"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 1,
    "transform": "s1"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeout</td></tr>
</table>
</details>

<details>
<summary>zoomInDown</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 0,
    "transform": "t0,-300 s0.3"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 1,
    "transform": "t0,0 s1"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeout</td></tr>
</table>
</details>

<details>
<summary>zoomInUp</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 0,
    "transform": "t0,300 s0.3"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 1,
    "transform": "t0,0 s1"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeout</td></tr>
</table>
</details>

<details>
<summary>zoomInLeft</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 0,
    "transform": "t-300,0 s0.3"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 1,
    "transform": "t0,0 s1"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeout</td></tr>
</table>
</details>

<details>
<summary>zoomInRight</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 0,
    "transform": "t300,0 s0.3"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 1,
    "transform": "t0,0 s1"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeout</td></tr>
</table>
</details>

## Zoom Exits

<details>
<summary>zoomOut</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 1,
    "transform": "s1"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 0,
    "transform": "s0.3"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeout</td></tr>
</table>
</details>

<details>
<summary>zoomOutDown</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 1,
    "transform": "t0,0 s1"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 0,
    "transform": "t0,300 s0.3"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeout</td></tr>
</table>
</details>

<details>
<summary>zoomOutUp</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 1,
    "transform": "t0,0 s1"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 0,
    "transform": "t0,-300 s0.3"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeout</td></tr>
</table>
</details>

<details>
<summary>zoomOutLeft</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 1,
    "transform": "t0,0 s1"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 0,
    "transform": "t-300,0 s0.3"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeout</td></tr>
</table>
</details>

<details>
<summary>zoomOutRight</summary>
<table>
<tr><th colspan="1">Initial</th><th colspan="2">Animation State</th></tr>
<tr><td rowspan="4">
<pre>{
    "opacity": 1,
    "transform": "t0,0 s1"
}</pre></td><td>CSS Attributes:</td>
<td><pre>{
    "opacity": 0,
    "transform": "t300,0 s0.3"
}</pre></td></tr>
<tr><td>Duration:</td><td>400</td></tr>
<tr><td>Delay:</td><td>0</td></tr>
<tr><td>Easing:</td><td>easeout</td></tr>
</table>
</details>
