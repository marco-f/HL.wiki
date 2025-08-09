<html><head></head><body><h1>HobbyLaser — G-Code Generation &amp; Streaming (English)</h1>
<h2>Overview</h2>
<p>This document describes the full workflow implemented in the repository: <strong>SVG / image → G-Code generation → settings window → 3 panes UI</strong> (connection &amp; GRBL settings, 3D view using three.js, status &amp; timing). It covers generation, preview, streaming to a controller using the Chrome Web Serial API, and keyboard jogging.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>
<p>Overview</p>
</li>
<li>
<p>Safety &amp; Requirements</p>
</li>
<li>
<p>High-level user flow</p>
</li>
<li>
<p>G-Code generation details</p>
<ul>
<li>
<p>SVG → vector (<code inline="">svg2gc</code>)</p>
</li>
<li>
<p>Image → raster (<code inline="">img2gc</code>)</p>
</li>
<li>
<p>Preamble / Postamble and metadata</p>
</li>
</ul>
</li>
<li>
<p>Line formatting, numbering &amp; checksum</p>
</li>
<li>
<p>3D visualization (three.js)</p>
</li>
<li>
<p>Serial connection &amp; streaming (Chrome WebSerial API)</p>
<ul>
<li>
<p>Connect / disconnect</p>
</li>
<li>
<p>Serial reader &amp; response parsing (<code inline="">readSerialData</code>)</p>
</li>
<li>
<p>Send with retry &amp; ACK (<code inline="">sendWithRetry</code>)</p>
</li>
<li>
<p>Buffered streaming pipeline (<code inline="">streamGCodeBuffered</code>)</p>
</li>
<li>
<p>Single-command overrides</p>
</li>
</ul>
</li>
<li>
<p>Keyboard Jogging (with key-action table)</p>
</li>
<li>
<p>UI: state, progress and panels</p>
</li>
<li>
<p>Best practices &amp; suggested improvements</p>
</li>
<li>
<p>Appendix: key code pointers</p>
</li>
</ol>
<hr>
<h2>Safety &amp; Requirements</h2>
<ul>
<li>
<p>Browser: Google Chrome / Chromium with Web Serial enabled.</p>
</li>
<li>
<p>Controller: GRBL-compatible device or other firmware that accepts serial G-Code.</p>
</li>
<li>
<p><strong>Laser safety</strong>: never operate lasers without proper PPE, enclosures, and safety practices.</p>
</li>
</ul>
<h2>High-level user flow</h2>
<ol>
<li>
<p>Load or draw an SVG or upload an image.</p>
</li>
<li>
<p>Open the "GCODE GENERATOR" settings, choose mode (<code inline="">cutter</code>, <code inline="">engrave</code>, or <code inline="">image</code>), and set parameters.</p>
</li>
<li>
<p>Press <code inline="">create</code> to generate G-Code (<code inline="">obj2gc()</code> dispatches to <code inline="">svg2gc()</code> or <code inline="">img2gc()</code>).</p>
</li>
<li>
<p>Connect to the controller and stream the job.</p>
</li>
</ol>
<h2>G-Code generation details</h2>
<h3>SVG → vector (<code inline="">svg2gc</code>)</h3>
<p>Converts SVG paths to point arrays, builds contour/fill, outputs G0/G1/M3/M5 commands.</p>
<h3>Image → raster (<code inline="">img2gc</code>)</h3>
<p>Reads pixel data, maps brightness to laser power, and outputs scanline-based G-Code.</p>
<h3>Preamble / Postamble</h3>
<p>Adds setup commands (<code inline="">G21</code>, <code inline="">G90</code>, optional <code inline="">M8</code>) and a safe return (<code inline="">M2</code>).</p>
<h2>Line formatting, numbering &amp; checksum</h2>
<p>Uses <code inline="">formatGcodeLine()</code> and <code inline="">checksum()</code> to prepend line numbers (<code inline="">N</code>) and append checksum (<code inline="">*</code>). Optional.</p>
<h2>3D visualization (three.js)</h2>
<p>Parses G-Code into 3D geometry (<code inline="">LineSegments</code>) and colors by laser power. Supports live reconstruction during streaming.</p>
<h2>Serial connection &amp; streaming (Chrome WebSerial API)</h2>
<p>Manages connect/disconnect, reads serial data, parses <code inline="">ok</code>/<code inline="">error</code>/<code inline="">alarm</code> messages, retries timed-out lines, and streams with a configurable buffer limit.</p>
<h2>Keyboard Jogging</h2>
<p>Supports both GRBL <code inline="">$J=</code> real-time jog and fallback <code inline="">G1</code> incremental moves. Keys are mapped as follows:</p>

Key | Axis / Action | Step Size (default) | Modifiers
-- | -- | -- | --
ArrowLeft | X− (left) | 1 mm | Shift = fast (10 mm), Alt = micro (0.1 mm)
ArrowRight | X+ (right) | 1 mm | Shift = fast (10 mm), Alt = micro (0.1 mm)
ArrowUp | Y+ (forward) | 1 mm | Shift = fast (10 mm), Alt = micro (0.1 mm)
ArrowDown | Y− (backward) | 1 mm | Shift = fast (10 mm), Alt = micro (0.1 mm)
PageUp | Z+ (up) | 1 mm | Shift = fast (10 mm), Alt = micro (0.1 mm)
PageDown | Z− (down) | 1 mm | Shift = fast (10 mm), Alt = micro (0.1 mm)
Space | Stop motion | — | —


<h2>UI: state, progress and panels</h2>
<p>Three panels: connection/GRBL controls, 3D view, and status/time display. Progress tracked via sent/total lines.</p>
<h2>Best practices &amp; suggested improvements</h2>
<ul>
<li>
<p>Modularize serial logic.</p>
</li>
<li>
<p>Add firmware profiles.</p>
</li>
<li>
<p>Offline simulation mode.</p>
</li>
<li>
<p>Configurable line-number/checksum.</p>
</li>
<li>
<p>Dynamic buffer size probing.</p>
</li>
</ul>
<h2>Appendix: key code pointers</h2>
<ul>
<li>
<p><code inline="">obj2gc()</code>, <code inline="">svg2gc()</code>, <code inline="">img2gc()</code>, <code inline="">sendGCODE()</code>, <code inline="">gcVIEW()</code>, <code inline="">readSerialData()</code>, <code inline="">sendWithRetry()</code>.</p>
</li>
</ul></body></html>