# Reference

This page carries one entry for every name `index.ts` exports, stating what the name is and what
it takes. A test in the suite reads the door and this page and holds the two equal, so a name added
or renamed without an entry fails the build.

[docs/GUIDE.md](GUIDE.md) teaches the package in order. [DESIGN.md](../DESIGN.md) states why the
design is what it is.

## Terms

**Figure units** are the units a picture is measured in. A figure declares its extent in them, and
no quantity in a figure is expressed in pixels.

**Graph units** are the numbers an axis counts through. A scale maps an interval of graph units onto
an interval of figure units.

A **mark** is one unit of what a painter draws: an outline with a fill, a stroke, or both, or a piece of text. A
**node** is one element of the tree a figure is written as, and flattening the tree yields the
marks.

A **path** is a sequence of subpaths. A subpath is a start point followed by **cubic Bézier
segments**, closed or open. A segment carries two control points and an endpoint, and not its start.

**Below the line** are values and timing, which change almost never. **Above the line** are figures
and painters. Nothing below the line imports anything above it.

## Numbers

These take and return plain numbers, so a vector, a colour channel and a uniform are interpolated
by the same four functions.

- `clamp(value, low, high)` — the value held inside the two bounds, whichever way round they are
  given.
- `lerp(from, to, along)` — the number `along` of the way from one to the other. An `along` outside
  0 to 1 reaches past that end rather than stopping there.
- `inverseLerp(from, to, value)` — how far along the span the value sits, which is `lerp` read
  backwards. A span of no width reports its start rather than dividing by zero.
- `remap(value, fromLow, fromHigh, toLow, toHigh)` — the same position in a second span as it held
  in the first.

## Colours

A colour in a figure is four channels and, where its author gave it one, the name a page themes it
under. It is not text, because a renderer in another language cannot resolve a CSS custom property
and a shader takes numbers. The text forms are still what a figure is written with, and these read
one in and write one back out.

- `colourFrom(colour, name)` — a colour built from its text, carrying `name` where one is given.
  A form `colourOf` does not read throws, naming the text it was given.
- `colourOf(colour)` — a colour read out of its text as `Rgba`, or nothing where the form is one
  this does not read. Hex takes three, four, six or eight digits. `rgb()` and `rgba()` take channels
  separated by commas or spaces, as numbers or percentages, and either name takes an alpha.
- `hexOf(rgba)` — a colour written back out as hex, six digits where it is opaque and eight where it
  is not. A hex read in and written back out is the hex that was read, which is what holds a figure's
  sheets byte for byte.
- `colourText(rgba)` — a colour written back out, as `rgb()` where it is opaque and `rgba()` where
  it is not. The channels are rounded, so the same colour reached two ways is the same string.
- `lerpColour(from, to, along)` — a colour `along` of the way from one to another. The walk is
  straight through each channel in sRGB, which is what CSS mixes in when nothing names a space. The
  mixed colour carries no name, since a page themes the two ends and has no value between them.
- `Rgba` — the four channels of a colour.
  - `r`, `g`, `b` — each channel, nothing to 255.
  - `a` — the alpha, 0 to 1.

## Easing curves

Each curve takes how far through a span the clock is, from 0 to 1, so the caller fixes the values at
both ends and the curve fixes only the pace between them. Four of the six are monotone, which means
the value never turns back. `overshoot` passes 1 before settling on it and `thereAndBack` returns to
0, so those two are named rather than chosen from a pair of flat flags.

- `Curve` — a function from how far through a span the clock is to how far through the change the
  value is.
- `CurveName` — the name of any curve this package holds, which is the closed set a figure as data
  may name.
- `linear` — no easing: the value moves at one rate the whole way.
- `easeIn` — quadratic, flat at the start, so the value leaves from rest and arrives at speed.
- `easeOut` — quadratic, flat at the end, so the value leaves at speed and settles rather than
  stopping dead.
- `smoothstep` — the cubic that is flat at both ends, Ken Perlin.
- `overshoot` — the back ease out, Robert Penner: the value passes its destination and returns to
  it, peaking at 1.100004 of the change 0.580103 of the way through.
- `thereAndBack` — a smoothstep over each half, so the value reaches its destination halfway through
  and is 0 at 1 rather than 1.
- `curveFor(fromFlat, toFlat)` — the curve for a span whose ends are flat or not. This is where the
  four monotone curves are chosen between, so a track and a timeline pace a change the same way.
- `curveNamed(name)` — the curve a `CurveName` stands for.
- `nameOfCurve(curve)` — the name of a curve, or `undefined` for one a caller wrote itself, which is
  what a writer checks before it claims a figure is expressible as data.
- `CURVE_NAMES` — every curve by name, sorted, which is the closed set a figure as data may name and
  what a validator holds a file to.

## Vectors

- `Vec2` — a point or a direction in the plane, `x` and `y`.
- `vec2(x, y)` — a `Vec2`, with the family of operations on the same name. The magnitude is not
  called `length`, because a function's own `length` is how many arguments it takes and cannot be
  written to.
  - `vec2.ZERO` — the vector at the origin.
  - `vec2.add(a, b)`, `vec2.sub(a, b)` — the two added, and the second taken from the first.
  - `vec2.scale(v, s)` — every component multiplied by a number.
  - `vec2.dot(a, b)` — the dot product.
  - `vec2.cross(a, b)` — the z of the three-dimensional cross product, which is the signed area of
    the parallelogram and says which side of `a` the vector `b` falls.
  - `vec2.magnitude(v)`, `vec2.distance(a, b)` — how long a vector is, and how far apart two points
    are.
  - `vec2.normalize(v)` — the same direction at length one. A zero-length vector is returned as zero
    rather than as not-a-number.
  - `vec2.perpendicular(v)` — turned a quarter turn anticlockwise, which is the direction an arrow
    head and a line's thickness are both measured along.
  - `vec2.rotate(v, radians)` — turned about the origin.
  - `vec2.angle(v)` — the direction it points, anticlockwise from the positive x axis, in radians
    between minus pi and pi.
  - `vec2.lerp(a, b, along)` — part of the way from one point to another.
- `Vec3` — a point or a direction in space, `x`, `y` and `z`.
- `vec3(x, y, z)` — a `Vec3`, with its own family on the same name.
  - `vec3.ZERO`, `vec3.add`, `vec3.sub`, `vec3.scale`, `vec3.dot`, `vec3.magnitude`,
    `vec3.normalize`, `vec3.lerp` — the same as their flat counterparts, in space.
  - `vec3.cross(a, b)` — the cross product, which is the direction at right angles to both.

## Intervals

An interval is the numbers from one bound to another. Either bound may be the larger.

- `Interval` — `from` and `to`, both readable and neither writable.
- `interval(from, to)` — an interval, with its family on the same name. The width is not called
  `length`, for the reason a vector's magnitude is not.
  - `interval.span(interval)` — how far it reaches, without a sign, so an interval given either way
    round reports the same width.
  - `interval.holds(interval, value)` — whether the value is inside, both bounds counting as inside.
  - `interval.ordered(interval)` — the same two bounds with the lower first, for anything that walks
    from one end to the other.
  - `interval.at(interval, along)` — a fraction of the way along, reaching past either bound when
    the fraction is outside 0 to 1.
  - `interval.clampTo(interval, value)` — the value held inside the two bounds.
  - `interval.remap(value, source, target)` — the place a value holds in one interval, read at the
    same place in another. A source of no width returns the target's first bound.

## Matrices

- `Transform2D` — nine numbers, column-major, which is the transform a group of marks carries and
  the one that maps figure units onto a surface. The entry at flat index `col * 3 + row` is the one
  in that column and row. It is named for what it is rather than for its shape, since a general three
  by three of the same nine numbers is published elsewhere and one name for two meanings is a type
  that passes where the other is wanted.
- `mat3` — the flat transform family.
  - `mat3.IDENTITY` — the transform that changes nothing.
  - `mat3.multiply(a, b)` — the product, applying `b` to a point first and then `a`, which is the
    order a group's transform sits outside its child's.
  - `mat3.translation(v)`, `mat3.scaling(v)`, `mat3.rotation(radians)` — a move, a scale, and a turn
    about the origin.
  - `mat3.transformPoint(m, v)` — the matrix applied to a point, taking the translation with it.
  - `mat3.transformDirection(m, v)` — the rotation and scale applied and the translation left out,
    which is what a direction needs: moving the picture must not move where an arrow points.
  - `mat3.scaleFactor(m)` — how much longer a length becomes under the transform. A transform
    scaling differently along each axis has no single answer, so this takes the mean of the two.
- `Mat4` — sixteen numbers, column-major, which is how a camera turns a place in the world into a
  place on the page. There is no inverse here, because a camera builds its view and its projection
  forwards and never undoes either.
- `mat4` — the space transform family.
  - `mat4.IDENTITY`, `mat4.multiply(a, b)`, `mat4.translation(v)`, `mat4.scaling(v)` — as their flat
    counterparts, in space.
  - `mat4.rotationX(radians)`, `mat4.rotationY(radians)`, `mat4.rotationZ(radians)` — a turn about
    each axis.
  - `mat4.lookAt(eye, target, up)` — the matrix that lines the world up with an eye.
  - `mat4.perspective({ fov, aspect, near, far })` — the projection that shrinks with distance.
  - `mat4.orthographic({ left, right, bottom, top, near, far })` — the projection that does not.
  - `mat4.transformPoint(m, v)`, `mat4.transformDirection(m, v)` — a point moved with the
    translation, and a direction moved without it.

## Tracks

A track is one value's keys over time. A control panel writes tracks and a figure reads them.

- `TrackValue` — what a key can hold: a number, a list of numbers, or a boolean. A boolean because a
  control can be a switch, and a list because a control can be a vector or a colour.
- `Key` — one keyed value.
  - `time` — seconds into the clip. A key past the clip's end is never reached.
  - `value` — the `TrackValue` held there.
  - `smooth` — whether the curve is flat here, which eases the segments either side.
  - `curve` — a `CurveName` the value leaves this key along, which overrides the pair of flat flags.
    It is a name and never a function, so a track stays data a file can hold.
- `Track` — one value's keys, in the order the sampler reads them.
- `Tracks` — every track by name, keyed by whatever the caller keys.
- `SAME_TIME` — how close two times count as one instant, which is half a frame at sixty a second.
  Setting a key twice at one time replaces rather than stacks.
- `sampleTrack(track, seconds)` — what a track is worth at a time, or null where it has no keys.
  Outside the keys the nearest one holds, so a track never invents a value before its first key.
- `sampleTracks(tracks, seconds)` — every track's value at a time, leaving out a track with no keys.
- `withKey(track, key)` — the track with one key set, replacing the key at that time where there is
  one.
- `withoutKey(track, seconds)` — the track with the key at that time taken out.
- `keyAt(track, seconds)` — the key sitting at a time, which is what a control reads to draw its
  button as set rather than empty.

## Expressions

An expression is a parameter a figure computes rather than states, written as data. The vocabulary is
closed and published, so a renderer implements a fixed list rather than a language, and a form outside
it is refused with a sentence naming what was asked for. The tree is over numbers and over points,
which is what lets one vocabulary carry a curve of one number, a field of a place, a surface of two
numbers and a pointwise map of a shape.

- `Expression` — one node of the tree. A bare number, boolean or point is a literal; every other form
  is a record with a `kind`, which is what tells a literal place from the `point` form.
  - `track` — a track's value at the time being drawn, by `name`.
  - `variable` — a bound value by `name`: the x of a curve, the place a field is read at, the two
    numbers of a surface.
  - `frame` — the `width`, `height`, `aspect` or `centre` of the frame the figure is drawn in, by
    `name`. The frame is the extent the figure declares resolved at the aspect being drawn, never the
    extent a view move has left, so a mark placed against the frame moves when the frame changes
    shape and a figure drawn with no frame refuses the expression with the measure named.
  - `point` — a place from its two members, `x` and `y`.
  - `member` — the `x` or the `y` of a place.
  - `arithmetic` — `+`, `-`, `*` or `/` over two numbers. Places are combined by the point calls
    instead, since dividing one place by another means nothing.
  - `compare` — `<`, `<=`, `>`, `>=`, `=` or `!=`, giving a true or false. Two places compare by both
    members.
  - `choice` — the `then` where `when` is true and the `otherwise` where it is false. Only the side
    taken is evaluated.
  - `call` — one of the published functions by `name`, with its `arguments`.
  - `path` — the geometry a `PathRecord` names, for the three calls that read a path. A path carries
    expressions of its own, so the parameters of the path are read at the same time as the expression
    around it.
  - `coords` — a pair of scales, which is what `slopeOf` reads a graph x against.
  - `camera` — the camera a `Camera3Record` names, built at the time the expression is read, which is
    what `project` places a point through.
- `ExpressionValue` — what an expression evaluates to: a number, a true or false, a place, a path, a
  pair of scales or a camera. A list-valued track has no form here and is named rather than read as its first
  number. A path and a pair of scales are values because the three calls that read geometry take them,
  and neither is arithmetic and neither is compared.
- `Variables` — the bound values by name.
- `Bindings` — what the names stand for: the `tracks` sampled at the time being drawn, the
  `variables` bound for the place being evaluated, and the `frame` the figure is drawn in.
- `Arithmetic` — the four operators.
- `Comparison` — the six comparisons.
- `EXPRESSION_FUNCTIONS` — every function an expression may name, sorted, which is thirty-seven names.
  The set is versioned the way the node set is. `lengthOf`, `pointAlong` and `slopeOf` are the three
  that read geometry, and `pointAlong` given a path with no points in it is refused rather than read.
  `project(camera, x, y, z)` is the place in space put on the page, which is what a wash whose axis
  follows the eye is written with. It gives the place whether or not the eye can see it, the way the
  camera's own `project` returns a point beside the depth it was at. The thirty-seven, in the order
  the set sorts them and with the arguments each takes:
  - Over one number: `abs`, `sign`, `floor`, `round`, `sqrt`, `exp`, `log`, `sin`, `cos`, `tan`,
    `asin`, `acos`, `atan`.
  - Over two numbers: `pow`, `atan2`, `min`, `max`, `hypot`.
  - Over three numbers: `clamp(value, low, high)` and `inverseLerp(from, to, value)`, and over five
    `remap(value, fromLow, fromHigh, toLow, toHigh)`.
  - `lerp(from, to, along)` — both ends numbers or both ends places, since a fraction of the way from
    a number to a place is nothing.
  - Over two places: `add`, `subtract`, `dot`, `cross`, `distance`.
  - Over one place: `magnitude`, `normalize`, `perpendicular`, `angle`.
  - `scale(place, by)` and `rotate(place, radians)`, each a place and a number.
  - `lengthOf(path)`, `pointAlong(path, fraction)` and `slopeOf(coords, path, x)`, the three that read
    geometry, and `project(camera, x, y, z)`.
- `evaluate(expression, bindings)` — the value an expression has for a set of tracks and variables.
  Division by nothing is left as the infinity the arithmetic gives, so a field sampled at a pole reads
  as a pole.

## Paths

- `Path` — a list of subpaths.
- `Subpath` — `start`, a run of `curves`, and `closed`. A closed subpath joins its end back to its
  start, which sets whether a fill has a straight edge there and whether the stroke has ends.
- `Cubic` — one piece: `control1`, `control2` and `to`. A piece carries where it ends and not where
  it began, which is why several calls here take the point it starts from as well.
- `straight(from, to)` — a straight segment written as a cubic, with the controls at a third and two
  thirds, which is the placement that leaves the pace even.
- `line(from, to)` — an open path of one straight segment.
- `polyline(points)` — an open run of straight segments.
- `polygon(points)` — a closed run of straight segments.
- `rect(corner, width, height, cornerRadius)` — an axis-aligned rectangle from its corner and its
  size. A `cornerRadius` above 0 rounds each corner by a quarter arc, held to half the shorter side.
- `circle(centre, radius)` — a circle as four cubic quarters, anticlockwise from the positive x
  axis.
- `arc(centre, radius, fromAngle, toAngle)` — an arc as a run of cubics, each covering at most a
  quarter turn. The sweep is cut into quarters because a single cubic drifts from a true arc as the
  angle it covers grows.
- `pointOn(from, curve, along)` — the point a parameter of the way along a cubic.
- `tangentOn(from, curve, along)` — which way a piece is heading at a parameter along it.
- `splitCurve(from, curve, along)` — one piece cut into two, both drawing what the whole drew, by de
  Casteljau's construction.
- `transformPath(path, m)` — every point of a path moved by a transform, which is how a group's
  transform reaches the geometry rather than being carried alongside it.
- `transformFill(fill, m)` — a fill through a transform, which is its gradient's axis and nothing
  else. A fill of one colour is returned as it stands.
- `transformGradient(gradient, m)` — a gradient's two ends through a transform, its stops untouched,
  since a stop is a share of the axis rather than a place.
- `pointCount(path)` — how many points a path holds, which is what two paths have to agree on before
  one can be walked into the other.
- `pathFromData(d)` — the path an SVG `d` attribute describes. Both cases of every command are read,
  so a relative run is resolved against where the last one ended. A command letter followed by more
  numbers than it takes repeats.
- `TOLERANCE` — how close two points come before this package reads them as the same place, as a
  distance in figure units. Every call that takes a tolerance defaults to this one, so a crossing, a
  cut, a flattening and a stitch agree about what counts as one place.

## Boolean operations

- `areaOf(path)` — how much a path encloses, positive where it is wound anticlockwise. An open
  subpath is closed by the straight run back to its start. Every subpath is added, so a ring written
  as two loops wound opposite ways is returned as the difference between the two discs.
- `unionOf(first, second, options)` — everything either path covers.
- `intersectionOf(first, second, options)` — only what both paths cover.
- `differenceOf(first, second, options)` — the first path with the second taken out of it.
- `BooleanOptions` — what the three combining calls take.
  - `tolerance` — how close two points come before they count as the same place, in figure units. It
    sets where two paths are read as crossing and which ends are read as meeting.

## Containment and intersection

- `flattenPath(path, options)` — every subpath as a run of points, each loop closed.
- `FlattenOptions` — what a flattening takes.
  - `tolerance` — how far a straight run may sit from the curve it stands for, in figure units.
- `windingAt(loops, point)` — how many times the loops wind round a point, counted along the ray
  heading in the positive x direction.
- `nearestEdge(loops, point)` — which edge of a flattening a point sits nearest, and which way it
  runs. This tells a piece lying along another path's edge from one merely near it, which the
  winding count cannot answer.
- `FlatEdge` — `gap`, how far the point is from that edge, and `heading`, which way the edge runs.
- `containsPoint(path, point, options)` — whether a path holds a point, under the nonzero rule. The
  path is flattened again on every call, so asking about many points needs one flattening and
  `windingAt` taken against it.
- `curveCrossings(fromFirst, first, fromSecond, second, options)` — every place two cubics cross, as
  a parameter along each and the point. Two curves covering the same stretch answer with the two
  ends of that stretch.
- `Crossing` — `alongFirst`, `alongSecond` and the `point` where they meet.
- `CrossingOptions` — what a crossing search takes.
  - `tolerance` — how close two pieces come before they count as meeting, in figure units. It
    sets which meetings are told apart rather than how sharp one is, since Newton's method
    supplies the sharpness afterwards.
- `cutPath(path, cuts, options)` — a path with every cut put in, drawing what it drew and holding
  one more piece per cut. A cut naming a piece the path does not have is ignored.
- `Cut` — where one cut falls: the `subpath`, the `curve` in it, and how far `along` that piece.
- `CutOptions` — what cutting takes.
  - `tolerance` — how close two cuts, or a cut and the end of a piece, are before they count as the
    same place, in figure units. It is read against each piece's own length, so a cut is made only
    where the piece it would leave behind is long enough to see.

## Arc length, trimming and interpolation

- `lengthOf(path)` — how long a path is, in figure units, across every subpath. It reads about six
  parts in a hundred million short of the truth, which is what Richardson extrapolation over its two
  sums of chords leaves.
- `pointAlong(path, fraction)` — the point a fraction of the way along a path, measured by length
  rather than by piece. A fraction outside 0 to 1 is held at the nearer end, and a path with
  no points returns nothing.
- `fractionNearest(path, place)` — the fraction of a path's length at the point on it nearest a
  place, which is the fraction `pointAlong` returns that point for. Each piece is sampled at 33
  parameters and the nearest is refined by golden-section search over the samples either side of
  it. A path with no length returns 0.
- `pathWindow(path, from, to)` — the piece of a path between two fractions of its own length, cut at
  both ends. A window covering the whole is the path itself, untouched, and a far end at or behind
  the near one is no path at all.
- `trimPath(path, fraction)` — the path up to a fraction of its total length. A fraction at or past
  one is the path itself, untouched.
- `dashPath(path, dash, dashOffset)` — the runs a dash pattern draws, one subpath per run, by the
  SVG rule: a pattern of odd length is repeated to make it even, a pattern that is empty, holds a
  value below nothing or sums to nothing draws the path solid, and the pattern restarts at each
  subpath. A closed subpath is cut across its seam rather than at it.
- `alignPaths(from, to)` — the two paths rewritten to the same shape of point list, each drawing
  exactly what it drew before.
- `lerpPath(from, to, along)` — part way from one path to another, point by point, after aligning
  them.

## The outline of a stroke

- `outlinePath(path, width, options)` — a path stroked at a width, as the filled outline of that
  stroke. An open subpath becomes one loop: the left side out, the cap, the right side back, and the
  cap at the start. A closed subpath becomes two loops wound against each other, which the nonzero
  rule reads as a ring. A width of nothing or less has no outline. The loop is built on a flattening,
  since the offset of a cubic is not a cubic.
- `widthAt(width, along)` — the width a stroke has a fraction of the way along its length, which for
  one number is that number wherever it is read.
- `widestWidth(width)` — the widest a stroke gets, which is the number a caller that has to pick one
  reads. A tick standing on an axis is measured against the line it stands on.
- `outlinedMarks(marks)` — the marks a painter draws, with every tapered stroke turned into the
  filled outline it is drawn as. `marksAt` runs it after the timeline, so the outline is in the marks
  a gate reads rather than only in what a painter writes. A mark whose stroke is one width is returned as it stands, so a
  list with no taper comes out unchanged and running it twice changes nothing. A shape carrying a
  fill as well leaves two marks, the fill under its own id and the outline under that id with
  `/stroke` on the end. Both painters run this over the marks they are given.
- `depthOrder(marks)` — the list a painter with no depth buffer draws, in the order it draws it. The
  list is split into stretches at every mark carrying no depth, since a mark carrying none clears the
  depths before it, and inside a stretch the marks are cut where their depths cross and the pieces
  painted furthest first. Two depths are equal along a straight line on the page, because the
  difference of two affine functions is affine, so a mark cut by that line has one depth order against
  everything it overlaps. A filled path is cut and closed along the line, by Sutherland and Hodgman's
  clip with the pieces split at their crossings first; a stroked path is cut at its centreline, and a
  dashed one leaves one mark per run carrying the length before it as its own offset. A piece carries
  its mark's id with the number of the piece on the end. A label is never cut and takes its place from
  the depth at its own anchor. A list holding no depth is returned as it stands. Both flat painters
  run this over the marks they are given, after `outlinedMarks`.
- `OutlineOptions` — what outlining takes. The caps, the joins and the miter limit are the SVG
  specification's, and so are the defaults.
  - `cap` — what the two ends of an open stroke are finished with: `butt`, `round` or `square`.
    Default `butt`.
  - `join` — what fills the wedge on the outside of a corner: `miter`, `round` or `bevel`. Default
    `miter`.
  - `miterLimit` — how far a miter may reach past its corner, as a multiple of the width, before the
    join is cut back to a bevel. Default 4.
  - `tolerance` — how far the outline may sit from the true offset, in figure units. Default a
    thousandth, which is a tenth of a pixel at the hundred pixels to the unit the demos draw at.

## Marks

A mark is what a painter draws. A figure names the painters that may draw it, so a mark may ask for
what one painter has and a painter not named refuses the figure rather than drawing it wrongly. There
are still no filters and no blend modes, and a clip is a rectangle and no other shape.

- `Colour` — `Rgba`, plus:
  - `name` — the CSS custom property a page overrides the channels under. The SVG painter writes
    `var(--name, #rrggbb)` where a colour has one and the hex alone where it does not, and every
    other painter reads the channels and ignores the name.
- `Depth` — how far a mark is from the eye, as a function of where on the page it is being drawn. The
  depth at the page point (x, y) is `a·x + b·y + c` and the smaller number is the nearer mark. Three
  numbers carry it exactly because a mark in space is a flat piece of the world: the depth of a plane
  is affine on the page under a parallel projection, and under a perspective projection the reciprocal
  of that depth is, which is the quantity a card interpolates across a triangle. Under a perspective
  projection the value is the negative of that reciprocal, which keeps the smaller number the nearer
  mark either way.
  - `a`, `b`, `c` — the coefficients, read against the page in figure units.
- `Fill` — how an inside is painted.
  - `colour` — the one colour this fill has, which is what anything needing a single colour reads, a
    contrast reading included.
  - `gradient` — the stops this fill is painted with, where it is painted with more than one colour.
    A fill carrying one is drawn as the gradient rather than as the colour beside it.
  - `rule` — `nonzero` or `evenodd`, which points count as inside a shape that crosses itself.
- `Gradient` — a run of colours along a straight axis. The axis is a pair of points rather than an
  angle and a length, because both painters take it that way, and it is in the mark's own units, which
  is what lets a group's transform carry it with the shape it fills.
  - `from`, `to` — the two ends of the axis.
  - `stops` — the colours, in the order they are painted.
- `Stop` — one colour of a gradient and where along the axis it sits.
  - `offset` — nothing at the start of the axis to one at its end.
  - `colour` — the colour.
- `Stroke` — how a line is painted.
  - `colour` — the colour.
  - `width` — one number in figure units, so a line reads the same weight at every size the figure is
    drawn at, or a `Taper`.
  - `cap` — `butt`, `round` or `square`, the shape of each end.
  - `join` — `miter`, `round` or `bevel`, the shape of each corner.
  - `dash` — lengths of the drawn and undrawn runs, in figure units.
  - `dashOffset` — how far into that pattern the line starts.
- `Taper` — a width that changes along the length of a stroke. The width leaves `from` for `to` along
  the named curve, read at the fraction of the whole path's length. A tapered stroke is drawn as the
  filled outline of its own path, since neither painter strokes at two widths.
  - `from`, `to` — the width where the path starts and where it ends, in figure units.
  - `curve` — the `CurveName` the width leaves `from` along. Default `linear`.
- `Width` — what a stroke's width may be: one number the whole way, or a `Taper`.
- `PathMark` — an outline to draw: its `path`, and a `fill`, a `stroke`, or both.
- `TextMark` — a piece of text to draw.
  - `at` — where its anchor sits.
  - `text` — the characters.
  - `size` — in figure units, like a stroke width.
  - `family`, `weight` — the font asked for.
  - `align` — `start`, `middle` or `end`, which end of the text sits at the anchor.
  - `baseline` — `alphabetic`, `middle` or `hanging`, where the anchor sits against the line of
    text.
  - `fill` — the colour the letters are painted.
- `Mark` — a `PathMark` or a `TextMark`. Every mark also carries the `id` it was named by, an
  `opacity`, and a `clip`.
  - `clip` — the `Bounds` the mark is drawn inside, in the figure's own units, with everything of it
    outside that rectangle cut away. It is in the figure's units rather than the mark's own, because a
    transform that turns takes a rectangle to a shape with corners off the axes and a path clip is
    what no card draws without counting a winding number. A shape whose whole reach falls outside its
    clip, half a stroke width included, is left out of the list rather than drawn invisibly. A text
    mark stays, since a text mark reaches only as far as its own anchor.

## The extent and the view

- `Extent` — how much of the world a figure shows, in its own units.
  - `width`, `height` — how many units across and up.
  - `centre` — where the middle of the frame sits, the origin unless named. A figure whose view
    follows something moves this rather than moving everything it draws.
- `ExtentChoice` — an extent, or a function of the surface's aspect and the time that returns one.
- `ViewAnimation` — the function a view entry holds: the extent the entries before it left and how
  far along, to the extent at that point.
- `ViewChange` — a view animation as a timeline entry, holding it under `view`. The wrapper is what
  lets one span list carry a change to the marks and a change to the view, since both are functions
  of two arguments and nothing at runtime tells them apart.
- `moveView(to)` — a move to an extent, from wherever the entries before it left the view. Fields the
  move does not name are left as they were, so a figure that only pans writes a `centre` and one that
  only zooms writes a `width` and a `height`.
- `followView(target, options)` — a view that follows a mark, holding it within a margin of the
  middle. The target is the middle of the named mark's own bounds, and a name that matches nothing
  leaves the view alone.
  - `within` — how far the target may sit from the middle before the view starts to follow it. The
    view holds still inside that margin and then pushes exactly as far as it must, so what a reader
    is looking at stays where they are looking.
  - `room` — how far the middle may travel from where it started, for a figure whose picture has its
    own edges.
  - `axis` — `x`, `y`, or both ways unless named.
- `frameView(targets, options)` — a view framing the named marks, grown to cover them rather than
  fitted to them, so the shape of the frame is the one it was handed and the picture does not stretch
  as the marks move.
  - `padding` — how many figure units of margin it leaves round them.
- `FollowOptions` — what a follow takes: `within`, `room` and `axis`, above.
- `FrameOptions` — what a framing takes: `padding`, above.
- `Fit` — `contain` fits the whole extent inside the surface; `cover` fills the surface and lets the
  extent run off the edges.
- `resolveExtent(choice, aspect, seconds)` — the extent a choice comes to at one shape of surface
  and one time.
- `byAspect({ wide, square, tall })` — an extent per shape of surface, for a figure whose
  composition does not survive being reframed. The two thresholds sit between sixteen by nine,
  square, and nine by sixteen.
- `matchingAspect(height)` — an extent that follows the shape of whatever it is drawn on. The height
  is fixed and the width follows the surface, so `contain` fits it exactly at any shape.
- `fractionOf(extent, across, up)` — a point given as a fraction of the frame rather than in figure
  units, with nothing at the bottom left and one at the top right. This is the only placement that
  is safe over something a figure cannot read, such as a shader.
- `viewMatrix(extent, fit, surfaceWidth, surfaceHeight)` — the one matrix taking figure units onto a
  surface, with the extent centred and the y axis flipped. A figure counts upward and both painters
  count downward from the top, and flipping here is what keeps the two from disagreeing.

## Bounds

- `Bounds` — a box, as an `x` interval and a `y` interval.
- `boundsOf(path)` — the box round a path, or nothing where it holds no points.
- `boundsOfMarks(marks)` — the box round a list of marks, or nothing where the list is empty. A text
  mark reaches only as far as its own anchor. How wide text is depends on which fonts the machine
  has, and nothing about a figure's layout may turn on that.
- `centreOf(bounds)` — the middle of a box, which is what a turn or a growth happens about when a
  figure names no other point.
- `overlapOf(one, other)` — the box both boxes hold, or nothing where they miss each other. Touching
  along an edge counts as meeting, so a box holds what sits exactly on its boundary.
- `grownBy(bounds, margin)` — the box reaching one margin further out on all four sides, which is
  what a stroke of a given width adds to the geometry it is drawn along.

## Graph coordinates

A scale is the mapping from the numbers on an axis to places in a figure. It is a value the caller
holds rather than something read back out of a drawn group, so a curve drawn over axes that were
never drawn works.

- `Scale` — `graph`, the numbers the axis counts through, and `units`, where those numbers land in
  figure units.
- `scaleOf(graph, units)` — a scale from those two intervals.
- `toUnits(scale, value)` — a number on the axis, as a place in figure units.
- `toGraph(scale, place)` — a place in figure units, as a number on the axis, which is what a reader
  pointing at the picture is asking for.
- `Coords` — an `x` scale and a `y` scale together.
- `coordsOf(x, y)` — the two scales as one value.
- `pointOf(coords, x, y)` — a pair of graph numbers as a point in figure units.

## Ticks

- `Tick` — `value`, in graph units and rounded to the decimals its own label shows, and `label`,
  what is written there.
- `tickStep(bounds, about)` — the gap between one tick and the next for an interval meant to carry about
  this many. An axis here keeps the bounds it was given, so the span is divided as it stands rather
  than rounded outward first.
- `ticksOn(bounds, about)` — every tick inside the interval, with the number each one shows.
- `labelFor(value, step)` — a tick's value written out, with as many decimals as its step needs and
  no more. The decimal count comes from the step rather than from the value, so every label along
  one axis is written to the same width.

## The tree

- `Style` — what a node paints with: `fill`, `stroke`, `opacity`, `family`, `weight` and `clip`. A
  style set on a group is handed down to its children. A `clip` inside a `clip` is the box both of
  them hold, since a group cannot show what the group above it has already cut away, and two that
  miss each other leave nothing under them at all. A clip stays where it was declared rather than
  riding a transform below it.
- `ShapeNode` — a named path with a style.
- `TextNode` — named text at a point, with a size, an alignment and a baseline. Its `text` may hold
  several lines separated by a newline, and `leading` is how far apart their baselines sit, in the
  same units as the size. A mark never carries a newline: a node of several lines flattens into one
  text mark per line, named `0`, `1` and so on under the node's own name.
- `GroupNode` — a named list of children, with an optional `transform` and `style`.
- `Node` — a `ShapeNode`, a `TextNode` or a `GroupNode`.
- `TextOptions` — a style, plus the `align`, `baseline` and `leading` a text node takes.
- `shape(name, path, style)` — a shape node.
- `text(name, at, content, size, options)` — a text node. A newline in `content` starts another
  line under the first.
- `LEADING` — how far apart two baselines sit against the size, when a text node names no leading of
  its own, which is six fifths.
- `group(name, children, options)` — a group node, taking a `transform` and a `style`.
- `flatten(root, transform, style)` — the tree resolved into the list a painter draws. A shape with
  neither a fill nor a stroke is left out rather than emitted invisible. An invisible mark costs a
  painter an element and turns up in a comparison between two frames as a change.

## The tree as data

A node record is the tree written as data rather than as calls. A record is a kind, a name and its
parameters, and a group's children are records. `shape`, `text` and `group` are the three kinds the
tree itself has, so a resolved record is the `Node` that `flatten` already walks. A record carries no
functions, which is what lets the same tree survive being written to a file and read back.

- `ShapeRecord` — a `kind` of `shape`, a `name`, a `path` as a `PathRecord`, and a `style`.
- `TextRecord` — a `kind` of `text`, a `name`, an `at` as an expression, a `content`, a `size` and the
  `options` a text node takes. The place is an expression because a reading hung off a frame that
  follows a mark moves as the view does.
- `GroupRecord` — a `kind` of `group`, a `name`, its `children` as records, and an optional
  `transform` and `style`.
- `DotRecord` — a `kind` of `dot`, a `name`, an `at`, a `radius` and a `fill`.
- `ArrowRecord` — a `kind` of `arrow`, a `name`, a `from`, a `to` and its `options`.
- `BraceRecord` — a `kind` of `brace`, a `name`, a `from`, a `to`, a `content` and its `options`.
- `CalloutRecord` — a `kind` of `callout`, a `name`, the `at` it names, the `to` its word sits at, a
  `content` and its `options`.
- `MatrixRecord` — a `kind` of `matrix`, a `name`, the rows of `entries` it draws and its `options`.
  An entry is a `TextContent`, so a template with a hole reads a number the figure is tracking and the
  matrix beside a mapped grid says what the map is doing while it does it.
- `MatrixRecordOptions` — what `matrix` takes, with the `at` it is centred on written as an
  expression.
- `TableRecord` — a `kind` of `table`, a `name`, the rows of `cells` it draws and its `options`.
- `TableRecordOptions` — what `table` takes, with the `at` it is centred on written as an
  expression.
- `ArrowRecordOptions` — a `stroke`, an optional `fill`, and a `head` and `spread` as expressions.
- `BraceRecordOptions` — a `stroke`, a `fill`, a `size`, a `depth`, and an optional `curl`, `padding`,
  `align`, `baseline`, `family` and `weight`. The distances are expressions and the size is a plain
  number.
- `CalloutRecordOptions` — a `stroke`, a `fill`, a `size`, and an optional `marker`, `align`,
  `baseline`, `family` and `weight`. A marker of nothing leaves the disc out, which is what a callout
  pointing at a moving point needs.
- `NumberLineRecord` — a `kind` of `numberLine`, a `name`, a `scale` and its `options`.
- `AxesRecord` — a `kind` of `axes`, a `name`, its `coords` and its `options`.
- `NumberPlaneRecord` — a `kind` of `numberPlane`, a `name`, its `coords` and its `options`.
- `RiemannBarsRecord` — a `kind` of `riemannBars`, a `name`, its `coords`, the curve as `of`, and its
  `options`. The curve is an expression of the bound variable `x`, the way a plot's is.
- `BarsRecordOptions` — what `riemannBars` takes, with `over` as an `IntervalRecord`, since a figure
  that walks the bars across a graph moves both ends of the run.
- `EquationRecord` — a `kind` of `equationNode`, a `name`, an `equation` and its `options`. The
  equation is resolved geometry, one path per glyph with the box round them, rather than the TeX it
  was typeset from, so a renderer draws the expression without MathJax and two machines draw the same
  glyphs.
- `EquationRecordOptions` — what `equationNode` takes, with `at`, `width` and `height` as
  expressions, since a figure may hang an expression off a frame that moves and fit it inside a share
  of the frame it is drawn in.
- `VectorFieldRecord` — a `kind` of `vectorField`, a `name`, its `coords`, the field as `of`, and its
  `options`. The field is an expression of the bound variable `at`, which is the place being sampled,
  giving the vector there.
- `FieldRecordOptions` — what `vectorField` takes, with `lengthOf` as an expression of the bound
  variable `magnitude` and `colourFor` as a `ColourChoice`. The expression form already spells the
  three lengths a field needs: a constant is a literal, a saturating length is arithmetic, and a
  threshold is a choice on a comparison.
- `ColourChoice` — what colour a mark read off a magnitude takes. A bare colour is a constant. A
  `bands` choice is a `first` colour and a list of `then` entries, each an `above` threshold and the
  `colour` that holds above it, read in order so the last threshold a magnitude clears sets the colour. It is
  a form of its own rather than an expression because the expression vocabulary has no colour.
- `Polyline3Record` — a `kind` of `polyline3`, a `name`, its `points` as `Point3Record`s, its `camera`
  and its `options`.
- `Dot3Record` — a `kind` of `dot3`, a `name`, an `at`, a `radius`, a `fill` and its `camera`.
- `Text3Record` — a `kind` of `text3`, a `name`, an `at`, a `content`, a `size`, its `camera` and its
  `options`.
- `Arrow3Record` — a `kind` of `arrow3`, a `name`, a `from`, a `to`, its `camera` and its `options`,
  which are an arrow's.
- `Scene3Record` — a `kind` of `scene3`, a `name`, its `entries` as `SceneEntryRecord`s and its
  `camera`.
- `SpaceEntryRecord` — one piece of a scene in space: the `points` its depth is measured from, and the
  `node` drawn for it. A scene sorts its pieces by the mean of their own depths, so the points are
  what order a piece rather than anything the node carries.
- `Axes3Record` — a `kind` of `axes3`, a `name`, its `camera` and its `options`.
- `FillRecord` — a fill whose `gradient` runs between two places an expression gives: a `from`, a `to`
  and its `stops`. Every `Fill` is one already, since a fixed place is a literal expression. What it adds is a wash whose axis moves,
  which is what the solid demo's pane runs along the recession from the eye. A record carrying a fill
  of its own takes one where a figure moves it, and the rest stay plain fills until a demo asks.
- `ShadeRecord` — what colour a cell of a surface is filled with: a `ramp` of fills read as even steps
  from nothing to one, and the `band` of the amount that ramp is spread over. Every normal of a
  surface drawn over a plane has a positive z, so a light with a positive z reaches part of a ramp
  alone and a band spreads the whole of it over the part the surface uses. A ramp rather than a
  function is what a file can carry, since a fill is a colour written as text and nothing here parses
  one.
- `Surface3RecordOptions` — what a surface takes beyond its own places: its `shade` as a
  `ShadeRecord`, its `light` as a `Point3Record`, and the `over`, `resolution`, `cull` and `stroke`
  its own call takes.
- `Surface3Record` — a `kind` of `surface3`, a `name`, its `of` as a `Point3Record` read from the
  bound variables `u` and `v`, its `camera` and its `options`.
- `SurfaceCellsRecord` — a `kind` of `surfaceCells`, a `name`, its `of` and its `options`. It carries
  no camera and takes the scene's, so a surface sharing a depth sort with a second surface is written
  as a piece of that scene.
- `SpaceCurveRecord` — a curve in space read from one parameter: its `of` as a `Point3Record` read
  from the bound variable `t`, its `resolution` and its `over` as a pair of expressions. It is not
  called a curve record on its own because `Curve` is already the name of an easing curve.
- `Curve3Record` — a `kind` of `curve3`, a `name`, its `curve` as a `SpaceCurveRecord`, its `camera`,
  its `options` and its `style`.
- `CurvePieces3Record` — a `kind` of `curvePieces3`, a `name`, its `curve` as a `SpaceCurveRecord` and
  the `options` each piece is drawn with. It carries no camera and takes the scene's, the way a
  surface's cells do, and it is the same curve `Curve3Record` writes cut into pieces a scene sorts.
- `Solid3RecordOptions` — what a solid takes, which is what a surface takes without `over`, since a
  solid fixes the runs of its two parameters itself.
- `SphereFields` — what a sphere carries: a `name`, a `centre` as a `Point3Record`, its `options` and
  its `radius`.
- `CubeFields` — the same with a `size`, which is the length of one edge.
- `CylinderFields` — the same with a `radius` and a `height`.
- `TorusFields` — the same with a `ring`, how far the middle of the tube stands from the axis, and a
  `tube`, how thick it is.
- `Sphere3Record` — a `kind` of `sphere3`, the sphere's fields and its `camera`.
- `SphereCellsRecord` — a `kind` of `sphereCells` and the sphere's fields. It carries no camera and
  takes the scene's, the way a surface's cells do.
- `Cube3Record` — a `kind` of `cube3`, the cube's fields and its `camera`.
- `CubeCellsRecord` — a `kind` of `cubeCells` and the cube's fields.
- `Cylinder3Record` — a `kind` of `cylinder3`, the cylinder's fields and its `camera`.
- `CylinderCellsRecord` — a `kind` of `cylinderCells` and the cylinder's fields.
- `Torus3Record` — a `kind` of `torus3`, the torus's fields and its `camera`.
- `TorusCellsRecord` — a `kind` of `torusCells` and the torus's fields.
- `Field3RecordOptions` — what a field in space takes beyond its own vectors: its `lengthOf` as an
  expression of the bound variable `magnitude`, in the world's own units, and its `colourFor` as a
  `ColourChoice`.
- `FieldArrows3Record` — a `kind` of `fieldArrows3`, a `name`, its `of` as a `Point3Record` read from
  the bound variables `x`, `y` and `z`, and its `options`. It takes the scene's camera, the way a
  surface's cells take it.
- `VectorField3Record` — a `kind` of `vectorField3`, a `name`, its `of`, its `camera` and its
  `options`.
- `PlaneRecord` — a flat plane in space: a `point` it passes through and the `normal` it faces along.
- `SectionRecord` — the curve where a plane cuts a surface, as the `of` surface, the `plane` and the
  `options` `sectionOf` takes. What it describes is runs of places in space rather than a node.
- `Section3Record` — a `kind` of `section3`, a `name`, its `curve` as a `SectionRecord`, its `camera`,
  the `options` each run is drawn with and its `style`. It resolves to a group whose children are
  `run0` upwards, one per run of the curve.
- `StreamlineRecord` — a run through a flat field: its `of` field as an expression of the bound
  variable `at`, its `from` seed, and the `options` `streamlineOf` takes. The step and the cap are
  plain numbers, since a step that followed a track would return a different number of points at
  every time and a morph pairs two runs up by their points.
- `Streamline3Record` — a `kind` of `streamline3`, a `name`, its `runs`, the surface they stand `on`
  read from `u` and `v`, its `camera`, the `options` each run is drawn with and its `style`. A run
  drawn in a plane is that plane written as a surface, so there is no second form for one.
- `SceneEntryRecord` — one entry of a scene: a `SpaceEntryRecord` written out, or one of the seven
  producers, which are `SurfaceCellsRecord`, `FieldArrows3Record`, the four solids' cells and
  `CurvePieces3Record`. A producer carries a kind and a written-out piece carries none, so a scene
  written before the producers existed still reads.
- `resolveSection(record, bindings)` — the runs of points where a plane cuts a surface, from the
  record naming both. A run whose two ends meet is returned with its first point repeated at the end.
- `resolveStreamline(record, bindings)` — the points a run through a flat field passes, from the
  record naming the field and the seed.
- `NodeRecord` — a `ShapeRecord`, a `TextRecord`, a `GroupRecord`, a `DotRecord`, an `ArrowRecord`, a
  `BraceRecord`, a `CalloutRecord`, a `NumberLineRecord`, an `AxesRecord`, a `NumberPlaneRecord`, a
  `RiemannBarsRecord`, an `EquationRecord`, a `VectorFieldRecord`, a `Polyline3Record`, a
  `Dot3Record`, a `Text3Record`, an `Arrow3Record`, a `Scene3Record`, an `Axes3Record`, a
  `Surface3Record`, a `VectorField3Record`, a `Section3Record` or a `Streamline3Record`. Each space
  kind carries its own camera, the way its call takes one. Every kind resolves through its own call, so a brace's curls, an arrow's head
  and an axis's tick list are each one piece of arithmetic with one set of gates over it. A graph
  frame's options are the values those calls already take rather than expressions: a frame is the
  furniture a figure draws its moving parts on, and widening a number to an expression later costs a
  minor rather than a major, since a bare number is a literal already.
- `TextContent` — what a text record draws: a plain string, or a `TextTemplate`.
- `TextTemplate` — a `template` string with numbered holes, `{0}` for the first and `{1}` for the
  second, and one `holes` entry per hole. `{{` writes one brace, which leaves a set in braces
  writable.
- `TextHole` — one number written into a template: its `value` as an expression, and the `precision`
  it is rounded and padded to. The precision is what keeps a hole following a track at one width as
  the number moves.
- `writeTemplate(content, bindings)` — the template with its holes filled, each hole written to its
  own precision. A hole naming an index the list has no entry for is refused, and so is a hole whose
  expression is a place or a true or false.
- `TimelineRecord` — the timeline written as data: its `spans` and its `duration`. The `duration` is
  past the end of the last span where a figure waits at the end, and is the last span's own end unless
  named.
- `SpanRecord` — one span: the `entry` it plays, its `from` and `to` in seconds, and the `curve` it is
  paced by, by name. The `after` offset a call takes and a stagger's gap are not here, since each is
  folded into the next `from` when the call is made and neither can be read back out of the numbers.
- `EntryRecord` — what one span changes: an `AnimationRecord` or a `ViewChangeRecord`, told apart by
  the kind.
- `resolveEntry(record, bindings)` — the entry a record describes, which is an animation or a view
  move.
- `resolveTimeline(record, bindings)` — the timeline a record describes, as the spans it is played
  from.
- `ExtentRecord` — what a figure declares its extent as: a fixed `Extent`, a `ByAspectRecord` or a
  `MatchingAspectRecord`. A fixed extent carries no kind, the way a fixed place in an expression
  carries none.
- `ByAspectRecord` — a `kind` of `byAspect` and the `wide`, `square` and `tall` extents it picks
  between.
- `MatchingAspectRecord` — a `kind` of `matchingAspect` and the `height` it holds.
- `ViewChangeRecord` — one view move written as data: a `MoveViewRecord`, a `FollowViewRecord` or a
  `FrameViewRecord`.
- `MoveViewRecord` — a `kind` of `moveView` and the extent `to` move to, whose fields are each
  optional.
- `FollowViewRecord` — a `kind` of `followView`, the `target` it follows and its `options`.
- `FrameViewRecord` — a `kind` of `frameView`, the `targets` it frames and its `options`.
- `resolveExtentChoice(record)` — the choice a record describes, as the fixed extent itself or the
  function that picks one from the shape of the surface. `resolveExtent` is what then reads a choice
  at an aspect.
- `InsetRecord` — an inset written as data: what it `shows`, the rectangle it draws `into`, its
  `fit`, the `view` move it puts its own extent through as a `ViewChangeRecord`, its `name`, what
  it `hides` and the `cornerRadius` it rounds its rectangle by. Every field is a value the records above already carry, so it adds no vocabulary.
- `resolveInset(record)` — the inset a record describes, with its view move built.
- `resolveViewChange(record)` — the view move a record describes, as the timeline entry it is played
  as. A kind outside the set is refused with a sentence naming it.
- `AnimationRecord` — one animation written as data: a `FadeInRecord`, a `FadeOutRecord`, a
  `FadeToRecord`, a `DrawRecord`, a `MoveByRecord`, a `MoveAlongRecord`, a `RotateRecord`, a
  `ScaleRecord`, a `GrowFromRecord`, a `MorphRecord`, a `MorphEquationRecord`, a `MorphGroupRecord`, an `IndicateRecord`, a
  `FlashRecord`, a `CircumscribeRecord` or a `CountToRecord`. A parameter is a plain value rather than an expression, since
  an animation is built once and then asked what the marks are at a fraction of its own span. A path
  is the exception, since a path record is the only form a path has and its own parameters are
  expressions.
- `FadeInRecord` — a `kind` of `fadeIn` and the `target` it fades.
- `FadeOutRecord` — a `kind` of `fadeOut` and the `target` it fades.
- `FadeToRecord` — a `kind` of `fadeTo`, the `target` and the `opacity` it fades to.
- `DrawRecord` — a `kind` of `draw` and the `target` it draws.
- `MoveByRecord` — a `kind` of `moveBy`, the `target` and the `offset` it is carried by.
- `MoveAlongRecord` — a `kind` of `moveAlong`, the `target` and the `path` it is carried along, as a
  `PathRecord`. A figure carrying something along a curve it also draws names the same form twice
  rather than writing the curve out beside the one it draws.
- `RotateRecord` — a `kind` of `rotate`, the `target`, the `angle` and its `options`. The point the
  turn happens about is the middle of the box round the marks unless the options name one, and it is
  read off the marks as they arrive, so a turn of a whole circle ends where it began.
- `ScaleRecord` — a `kind` of `scale`, the `target`, the factor `to` and its `options`.
- `ApplyMatrixRecord` — a `kind` of `applyMatrix`, the `target`, the `matrix` it reaches and its
  `options`. The map is reached entry by entry from the identity, about the origin of the figure's
  units unless the options name a pivot.
- `GrowFromRecord` — a `kind` of `growFrom`, the `target` and the point it grows `from`.
- `MorphRecord` — a `kind` of `morph`, the `target` and the `into` shape it becomes, as a
  `PathRecord`.
- `MorphEquationRecord` — a `kind` of `morphEquation` and the two targets `from` and `to`. It names no
  geometry, since both expressions are already in the scene and the glyphs are paired at play time.
- `MorphGroupRecord` — a `kind` of `morphGroup` and the two targets `from` and `to`. It names no
  geometry, since both groups are already in the scene and their marks are paired at play time.
- `CountToRecord` — a `kind` of `countTo`, the `target`, the `from` and `to` values and the
  `precision` the number is written to. The call keeps its writer, since a count of a population needs
  a form no precision spells, and a figure that needs one writes the count as a text hole following a
  track instead.
- `IndicateRecord` — a `kind` of `indicate`, the `target` and its `options`.
- `FlashRecord` — a `kind` of `flash`, the `target` and its `options`.
- `CircumscribeRecord` — a `kind` of `circumscribe`, the `target` and its `options`. It names its
  target alone, the way a flash does: the marks each adds carry the target's own name in front of
  theirs, so a record naming them again would be a second place the same name is written.
- `ShowPassingFlashRecord` — a `kind` of `showPassingFlash`, the `target` and its `options`. It names
  its target alone, the way a flash does, since the light carries the lit mark's own name in front of
  its own.
- `WaveRecord` — a `kind` of `wave`, the `target` and its `options`.
- `WiggleRecord` — a `kind` of `wiggle`, the `target` and its `options`.
- `WriteRecord` — a `kind` of `write`, the `target` and its `options`. How far a sweep runs across a
  string is in the `options` rather than measured, since nothing here measures one.
- `resolveAnimation(record, bindings)` — the animation a record describes, as the `Animation` the timeline
  already plays. A kind outside the set is refused with a sentence naming it. A target stays an id or
  the front of one, so naming a group reaches everything inside it.
- `resolveNode(record, bindings)` — the record walked into the node it describes. The bindings reach
  every expression a record carries: the text holes, the parameters of every path, and the places and
  distances an annotation is built from. A kind outside the set is refused with a sentence naming it.
  A text size is a plain number rather than an expression, since a figure that grows a label does it
  with `scale` over the marks.
- `PathRecord` — one path written as data, either a named form with its parameters or its cubics. A
  figure chooses between the two per path rather than by a rule: a named form is shorter and says what
  the shape is, and cubics carry a shape no named form describes. Every parameter is an `Expression`,
  so a shape a track drives is the same form as a shape that stands still, and a bare number and a
  bare point are literals. `straight` has no form here, since it returns one `Cubic` rather than a
  path.
  - `line` — `from` and `to`.
  - `polyline` — `points`, as an open run of straight segments.
  - `polygon` — `points`, closed.
  - `rect` — a `corner`, a `width`, a `height` and a `cornerRadius`, which may be left out.
  - `circle` — a `centre` and a `radius`.
  - `arc` — a `centre`, a `radius`, and `from` and `to` in radians, anticlockwise.
  - `data` — `d`, the path data of an SVG `d` attribute.
  - `cubics` — `subpaths`, the path itself, since a subpath is a point, a list of cubics and whether it
    closes and is already data.
  - `plot` — `coords`, the curve as `of`, an optional `resolution` and an optional `over`. The curve is
    an expression of the bound variable `x`, which is a rule rather than a field, since a figure naming
    its own variable would be a renderer looking a name up rather than binding one.
  - `areaUnder` — `coords`, the `curve` as a record, and an optional `baseline`.
  - `tangentAt` — `coords`, the `curve` as a record, the `x` it is read at, and an optional `reach`.
    The curve is the plotted path rather than the function behind it, so the region and the curve laid
    over it are one piece of geometry and cannot come to disagree.
  - `bracePath` — `from`, `to`, a `depth` and an optional `curl`.
  - `union`, `intersection` and `difference` — `first` and `second` as records, and a `tolerance`. The
    operation is a form here rather than geometry a figure carries, because the answer's cubics are
    none of the operands' and a disc walking through another changes the answer every frame. The
    tolerance is a plain number, since nothing a figure animates changes how close two points come
    before they count as one place.
- `IntervalRecord` — a run of numbers whose `from` and `to` may follow a track. A plain `Interval` is
  one already, since a bare number is a literal.
- `resolvePath(record, bindings)` — the geometry a path record names, with its parameters read against
  the tracks and variables. A form outside the set is refused with a sentence naming what was asked
  for, since a figure read from a file carries whatever the file says, and so is a place where a number
  belongs or a number where a place belongs.

## Text sizes

- `TextRole` — what a piece of text is doing: `title`, `note`, `label` or `tick`. A title says what
  the picture is, a note is a remark beside the picture, a label is a tag on a mark, and a tick is a
  number on an axis.
- `TextScale` — the four sizes, one per role, largest to smallest.
- `TEXT_RATIO` — the step between one role and the next, which is the square root of two, so a note
  is twice a tick and a title is twice a label.
- `textScale(tick, ratio)` — the four sizes built up from the size the ticks take. `ratio` defaults
  to `TEXT_RATIO`.

## Graphs

- `plot(coords, of, options)` — the curve of a function over a run of x, as one subpath per stretch
  of it that is on the graph. Each piece is a Hermite cubic carrying the sample's own slope, which
  is what makes the curve pass through both samples at both slopes.
- `PlotOptions` — what plotting takes.
  - `resolution` — how many pieces the curve is cut into.
  - `over` — the run of x the curve is drawn over, the whole width of the graph where it is left
    out.
- `parametric(coords, of, options)` — the curve of a function of one number to a place on the graph,
  as one subpath per stretch of it that is on the graph. A curve is cut across the width as well as
  the height, since a parameter carries it across both, and a closed curve wholly on the graph is one
  closed subpath. The default of 96 samples draws a unit circle within 4.3e-7 of the true radius.
- `ParametricOptions` — what a parametric curve takes.
  - `resolution` — how many pieces the curve is cut into.
  - `over` — the run of the parameter the curve is drawn over, nothing to one where it is left out.
  - `closed` — whether the last place joins back to the first, which is also what makes the direction
    at the seam read across the join rather than one-sidedly.
- `polar(coords, of, options)` — the curve of a radius at each angle, about the place both axes read
  as nothing, which is `parametric` under the map from polar coordinates to a place. A negative radius
  places the point opposite the angle rather than being refused, which is what draws the second half of
  a rose with an odd number of petals.
- `PolarOptions` — what a polar curve takes, which is what a parametric curve takes. The one difference
  is the default of `over`: the natural run of an angle is a whole turn where the natural run of a
  parameter is nothing to one.
- `implicit(coords, of, options)` — the curve where a function of two numbers reaches a level, by
  marching squares over a fixed grid, as one subpath per run of it. A crossing is found by halving a
  cell edge and the direction at it comes from the gradient, so the default of 64 cells draws a unit
  circle within 2.3e-7 of the true radius. The count of places is the count of crossings the function's
  own level set makes, which is why this is the one curve here that cannot be a morph's source.
- `ImplicitOptions` — what an implicit curve takes.
  - `level` — the value the curve is drawn at, nothing where it is left out.
  - `resolution` — how many cells across and up. One number is both.
  - `over` — the runs sampled, each the whole of the graph that way where it is left out.
- `areaUnder(coords, curve, options)` — the region between a plotted curve and a level line, closed,
  one subpath per subpath of the curve. The top is the path the caller drew rather than a second plot
  of the function behind it.
- `AreaOptions` — what a region takes.
  - `baseline` — the height the region is measured down to, the axis itself where it is left out. A
    height off the graph sits at the near edge instead.
- `riemannBars(name, coords, of, options)` — the bars under a curve, each named by its place in the
  run so a stagger can reach them one at a time. A bar whose top is off the graph is cut at the
  edge.
- `BarsOptions` — what the bars take.
  - `fill`, `stroke` — how they are painted. The style sits on the group, which is what lets the
    whole run fade as one group.
  - `bars` — how many the run is cut into.
  - `over` — the run of x they cover, the whole width of the graph where it is left out.
  - `height` — `left`, `right` or `middle`, where in each bar its height is read.
  - `baseline` — the level the bars stand on.
- `slopeOf(coords, curve, x)` — the slope a plotted curve has at a graph x, read off the cubic that
  covers that x, and `NaN` where the curve does not reach it. A cubic written through samples of a
  quadratic carries that quadratic with nothing left over, so a parabola reads exactly.
- `tangentAt(coords, curve, x, options)` — the tangent to a plotted curve at a graph x, as a straight
  line cut where it leaves the graph. Nothing where the curve does not reach that x.
- `TangentOptions` — what a tangent takes.
  - `reach` — how far the line reaches either side of the point, in graph units.

## Axes and grids

- `numberLine(name, scale, options)` — one axis as a group: the line, the ticks under `ticks`, the
  labels under `labels` and the tips under `tips`. Each tick and label is named after the number it
  shows, so an animation naming one follows that number when the axis is rebuilt over a different
  range.
- `NumberLineOptions` — what a number line takes.
  - `stroke` — the line, its ticks and the outline of its tips.
  - `fill`, `size` — the labels and the tips, and how big the labels are in figure units. Nothing is
    written where either is missing.
  - `at` — where the line sits on the other axis, in figure units.
  - `direction` — `across` or `up`.
  - `ticks` — about how many are wanted. The step is a round number, so the count is near this
    rather than equal to it.
  - `tickLength` — how far a tick reaches across the line in total, half either side.
  - `gap` — from the end of a tick to the label's own anchor.
  - `tip` — how long the head at each end is. Nothing is drawn where this is zero.
  - `spread` — how wide a head is across its base, against its length.
  - `family`, `weight` — the font the labels are asked for.
  - `skipZero` — leaves the label at zero out, which a second axis crossing here needs.
  - `crossedAt` — the number on this line another line crosses it at. The label there is written
    below and to the left of the crossing, since under it is where the other line already is.
- `axes(name, coords, options)` — two number lines under one group, named `x` and `y`, each crossing
  the other at that other's zero. Where zero is outside an interval the line sits at the near edge.
- `AxesOptions` — the number line's own options without `at`, `direction` and `skipZero`, which a
  pair of axes sets for itself.
- `numberPlane(name, coords, options)` — the grid behind a graph: a line standing on each tick of
  both axes, and fainter lines dividing the gaps between them.
- `NumberPlaneOptions` — what the grid takes.
  - `stroke` — the lines standing on the ticks, handed down from the group so the whole grid fades
    as one group.
  - `minors` — how many gaps each step is divided into.
  - `minorOpacity` — how much of the stroke a minor line is drawn with. A grid a reader notices is a
    grid competing with the curve on top of it.
  - `minorWidth` — how wide a minor line is against a major one.
  - `ticks` — about how many ticks each axis carries.

## Fields on a graph

- `vectorField(name, coords, of, options)` — the arrows of a field over a graph, one group per
  sample. Each is named by its column and row, so a stagger can reach them one at a time. A sample
  sits at the middle of its cell rather than on the grid line.
- `VectorFieldOptions` — what a flat field takes.
  - `lengthOf` — how long an arrow is, in figure units, from the magnitude at its own sample. A
    length in graph units under two axes counting at different rates would draw arrows pointing one
    way several times shorter than arrows pointing the other at the same magnitude.
  - `colourFor` — what colour an arrow is, from that same magnitude.
  - `width` — how wide a shaft is, in figure units.
  - `resolution` — how many samples across and up. One number is both.
  - `over` — the runs of x and y sampled, each the whole of the graph that way where it is left out.
  - `head` — how long a head is, in figure units. Four times the shaft's width unless named.
  - `spread` — how wide a head is across its base, against its length.
- `streamlineOf(of, from, options)` — the streamline of a field through a seed point, in graph
  units. The run stops when it leaves the region, reaches its step cap, or stands where the field is
  too small to point anywhere.
- `StreamlineOptions` — what a streamline takes.
  - `step` — how far each step moves, in graph units. The step is a distance rather than a time,
    which is what keeps the points evenly spaced.
  - `steps` — how many steps the run takes at most, in each direction it is run.
  - `within` — the region the run is held inside, as an `x` and a `y` interval. It has no edges
    where this is left out.
  - `direction` — `forward`, `backward` or `both`. Both puts the backward half first, so the points
    read from one end of the curve to the other.
  - `least` — the magnitude below which the field is taken to have vanished, in graph units.

## The camera

- `Projection` — how a point in front of the eye becomes a place on the page. `near` is the plane in
  front of which nothing is drawn, and `place` does the mapping.
- `perspective(choice)` — an eye that sees objects smaller the further off they are.
- `PerspectiveChoice` — what that eye takes.
  - `fov` — the angle the frame covers up and down, in radians.
  - `height` — how tall the frame is in figure units, so handing this the extent's own height makes
    the picture fill the frame.
  - `near`, `far` — the two planes the projection is built between.
- `orthographic(choice)` — an eye that sees everything at the size it is, however far off. Nothing
  shrinks with distance, so there is no divide, no clip box, and nothing is ever cut away.
- `OrthographicChoice` — what that eye takes.
  - `scale` — how many figure units across the frame one world unit becomes.
- `camera3(choice)` — an eye at a point looking at another, which a caller holds and hands to every
  builder that works in space.
- `Camera3Choice` — what a camera takes: `eye`, `target`, `up`, and a `projection`. An `up` lying
  along the line of sight has no sideways direction in it. That gives a camera placing every point
  at the middle of the frame, and it is a pose the caller has to avoid.
- `Camera3` — the camera itself: the choice it was built from, the `view` matrix kept so a caller
  with many points does not rebuild it per point, and `project`.
- `Projected` — where one point landed.
  - `at` — the place in figure units, measured from the middle of the frame.
  - `depth` — how far the point is from the eye along the way the camera looks. A depth sort orders
    by this rather than by the straight-line distance to the eye.
  - `inFront` — whether the point is further off than the near plane. A point that is not is still
    given a place, and that place is meaningless.
- `ProjectionChoice` — a projection written as data: a `kind` of `perspective` or `orthographic`, with
  the parameters its own builder takes. A built `Projection` carries `place`, which is a function, so a
  figure stores the choice.
- `resolveProjection(choice)` — the projection a choice names. A form outside the set is refused with
  a sentence naming it.
- `Point3Record` — a place in space whose `x`, `y` and `z` may each follow a track. A plain `Vec3` is
  one already, since a bare number is a literal. It is three expressions rather than one because the
  expression form is over numbers and points on the page and has no value for a place in space.
- `Camera3Record` — a camera written as data: an `eye`, a `target`, an optional `up` as
  `Point3Record`s, and an optional `projection` as a `ProjectionChoice`.
- `resolvePoint3(record, bindings, what)` — a place in space read out of its three expressions.
- `resolveCamera(record, bindings)` — the camera a record describes, built at the time its expressions
  are read for.

## Drawing in space

Every builder here returns the flat nodes the rest of the package already draws, so the same
animations reach a picture in space and a picture on a graph.

- `SpaceEntry` — one piece waiting to be sorted: the `points` it was built from and the `node` that
  draws it. A figure holding two surfaces that pass through each other sorts all of their pieces
  together.
- `scene3(name, entries, camera)` — a group whose children are ordered back to front, which is the
  painter's algorithm. Two pieces that pass through each other, and three that overlap in a ring,
  have no one order at all, and the answer for those is smaller pieces.
- `polyline3(name, points, camera, options)` — a run of straight segments through points in space.
- `Polyline3Options` — a style, plus:
  - `close` — whether the last point joins back to the first. A run the near plane cut is returned
    open however this is set, since closing it would draw an edge that is nowhere in the world.
- `dot3(name, at, radius, fill, camera)` — a disc marking a point in space. Its radius is in figure
  units and does not shrink with distance, because a dot marks where something is rather than how
  big it is.
- `text3(name, at, content, size, camera, options)` — a label at a point in space. The letters stay
  upright and stay the size they are given, since a label is read rather than seen in perspective.
- `Text3Options` — the text options, plus:
  - `offset` — how far the label stands off the point it names, in figure units, applied after the
    point is placed.
- `arrow3(name, from, to, camera, options)` — a line between two points in space with a head at the
  far end. The head is a flat triangle at the projected tip, so it stays the size it was given
  however steeply the arrow points away. An arrow whose far end is behind the eye is cut at the near
  plane and drawn with no head.
- `Arrow3Options` — the same options a flat arrow takes.

## Fields, surfaces and axes in space

- `vectorField3(name, of, camera, options)` — a field of vectors in space, drawn as arrows ordered
  back to front.
- `fieldArrows3(name, of, camera, options)` — the same arrows as pieces waiting to be sorted, for a
  figure that mixes them with pieces of its own. A sample whose vector is nothing draws no arrow.
- `VectorField3Options` — the arrow options, plus:
  - `over` — the box the samples are taken in, 0 to 1 each way unless named.
  - `resolution` — how many samples each way. One number is all three.
  - `lengthOf` — how long an arrow is, in the world's own units rather than the figure's. A far
    arrow drawing shorter than a near one of the same magnitude is what says which is far. Its head
    is still in figure units, since the head is drawn on the page.
  - `colourFor` — what colour an arrow is, from that same magnitude.
- `surface3(name, of, camera, options)` — a surface given by a function of two parameters, drawn as
  a grid of four-cornered cells ordered back to front.
- `surfaceCells(name, of, camera, options)` — the same cells before they are put in an order. Each
  cell carries the name it was given ahead of its own place in the grid. An animation can then name
  a whole surface once its cells are mixed with another's.
- `Surface3Options` — what a surface takes.
  - `over` — the runs of the two parameters, 0 to 1 each unless named.
  - `resolution` — how many cells each way.
  - `shade` — the fill a cell takes, given how squarely it faces the light. That amount is one
    facing the light head on, a half edge on, and nothing facing away. The author supplies this
    rather than naming two colours to mix, because a colour here is text.
  - `light` — which way the light comes from, over the shoulder of an eye on the positive z axis
    unless named.
  - `cull` — whether a cell facing away from the eye is left out. Off by default, because a count
    that changes as the camera turns is a count no gate can hold.
  - `stroke` — how the edge of each cell is drawn.
- `sphere3(name, centre, radius, camera, options)` — a sphere as one scene of its own cells. The
  first parameter runs once round the axis and the second from the pole below the centre to the pole
  above it, which is the order that leaves every cell facing away from the centre.
- `sphereCells(name, centre, radius, camera, options)` — the same cells before they are put in an
  order. The row of cells at each pole has an edge collapsed to one point, and those cells face the
  way the surface does there rather than nowhere.
- `cube3(name, centre, size, camera, options)` — a cube as one scene of its own cells, six patches of
  one cell per step each way, each face named by the axis it faces and which way along it.
- `cubeCells(name, centre, size, camera, options)` — the same cells before they are put in an order.
- `cylinder3(name, centre, radius, height, camera, options)` — a cylinder standing on the axis through
  its centre, as one scene of a side and two caps. The ring at the middle of each cap is one point.
- `cylinderCells(name, centre, radius, height, camera, options)` — the same cells before they are put
  in an order, the side first and then the cap above and the cap below.
- `torus3(name, centre, ring, tube, camera, options)` — a torus lying about the axis through its
  centre, as one scene of its own cells. The first parameter runs once round the ring and the second
  once round the tube.
- `torusCells(name, centre, ring, tube, camera, options)` — the same cells before they are put in an
  order.
- `Solid3Options` — what a solid takes, which is what a surface takes without the runs of its two
  parameters. A solid fixes those itself, since a sphere over half of one is not a sphere.
- `axes3(name, camera, options)` — the three axes as a group, one child per axis, each holding its
  line under `line`, its ticks under `ticks`, its labels under `labels` and, where it is named, its
  name under `name`.
- `Axes3Options` — what the axes take.
  - `x`, `y`, `z` — the run of each axis in world units, minus one to one unless named.
  - `stroke` — the lines and their ticks.
  - `fill`, `size` — the labels, and how big they are in figure units. Nothing is written where
    either is missing.
  - `ticks` — about how many are wanted on each axis.
  - `tickLength` — how far a tick reaches across its axis in world units, half either side.
  - `gap` — from the projected tick to the label's own anchor, in figure units.
  - `names` — what each axis is called, written past its far end under `name`. An axis this does not
    name carries no name.
  - `family`, `weight` — the font the labels are asked for.
  - `over` — whether the axes are drawn over the picture rather than inside it. Their marks then carry
    no depth, so nothing in the scene hides a line or a tick number, and a mark carrying no depth
    clears the depths of the marks before it. Left out, the axes stand in the scene like anything else
    and a surface in front of one hides it.
- `curveOf3(of, options)` — the places a curve in space passes through, in order, both ends of the run
  included, so the count is one more than the resolution. Nothing here draws them: `polyline3` draws one
  run, and a scene sorts a run against the solid it lies on.
- `Curve3Options` — what a curve in space takes.
  - `resolution` — how many steps the run is cut into.
  - `over` — the run of the parameter, nothing to one where it is left out.
- `curvePieces3(name, of, camera, options)` — the same curve as one piece per step of its run, each an
  entry a scene sorts on its own, so a helix round a cylinder is painted with the half behind it
  hidden. Each piece is named for its place along the run under the name given. A curve sorted whole
  takes the depth of its middle and is painted entirely in front of the solid or entirely behind.
- `CurvePieces3Options` — a curve's own options and the `Style` each piece is drawn with. The `cap` is
  round where the style leaves it out, since consecutive pieces are separate strokes.
- `resolveSpaceCurve(record, bindings)` — the places a curve in space passes through, from the record
  naming the curve and the run of its parameter.
- `sectionOf(of, plane, options)` — the runs of points where a plane cuts a surface, in space. A run
  whose two ends meet is returned with its first point repeated at the end, so drawing the points as
  they are given draws the loop closed.
- `Plane` — `point`, somewhere the plane passes through, and `normal`, which way it faces. The
  normal's length does not matter.
- `SectionOptions` — what a section takes.
  - `over` — the runs of the two parameters, 0 to 1 each unless named.
  - `resolution` — how many samples each way.
  - `tolerance` — how close two ends come before they are read as the same place.

## Animations

An animation takes the marks and a fraction of its span and returns the marks as they stand at
that fraction. Every one of them is nothing at the beginning of its span. Every mark it adds is in
the list at every fraction, at zero opacity where it is not yet visible. A mark arriving part way
through would turn up in a comparison between two frames as something that changed.

The first argument of each is the name of what it changes, which reaches a mark and every mark under
a group of that name.

- `Animation` — the function itself: the marks and how far along, to the marks at that point.
- `fadeIn(target)` — from nothing to whatever opacity the mark already had, so a mark that is half
  faded by design does not become solid on the way in.
- `fadeOut(target)` — to nothing, from whatever opacity the mark had.
- `fadeTo(target, opacity)` — a mark's own opacity walked to a value, for a figure that needs a
  mark dimmed rather than gone.
- `draw(target)` — drawn on from one end rather than switched on. A text mark has no path to walk
  along, so it fades instead.
- `moveBy(target, offset)` — moved by an offset in figure units, which reaches the geometry rather
  than riding alongside it.
- `moveAlong(target, path)` — carried along a path at a steady pace, by length rather than by piece.
  What it moves is the offset from the path's own start, so a mark placed elsewhere travels the same
  shape from where it stands.
- `rotate(target, angle, options)` — turned about a point, by an angle in radians. A text mark's
  anchor moves and its words stay upright.
- `scale(target, to, options)` — grown or shrunk about a point, from one factor to another.
- `ScaleOptions` — `AboutOptions`, plus:
  - `from` — what it is scaled by at the start of the span, which is its own size.
- `applyMatrix(target, m, options)` — a linear map carried over the marks it names, reached entry by
  entry from the identity. Its pivot is the origin of the figure's units rather than the middle of the
  box round the marks, since a linear map is defined about the origin. The determinant halfway to a
  turn by an angle is `(1 + cos angle) / 2`, so a quarter turn halves the area on the way and a half
  turn flattens every point onto one line. A figure that needs the turn itself uses `rotate`.
- `growFrom(target, from)` — grown from nothing at a point. Left out, the point is the middle of the
  box round the marks. At the end of the span it is the marks themselves rather than the marks
  rebuilt through a transform, so a finished growth leaves the geometry the author wrote.
- `AboutOptions` — what a change happening about a point takes.
  - `pivot` — the point it happens about, the middle of the box round the marks unless named.
- `morph(target, into)` — one shape becoming another, point by point, the two paths aligned first. A
  mark with no path is left alone.
- `morphEquation(from, to)` — one typeset expression walked into another, the shared glyphs staying
  put and only the difference moving. A paired glyph is drawn once rather than cross-faded, since
  two copies of one letter at half opacity through the middle of a span is a ghost.
- `morphGroup(from, to)` — one group of marks walked into another, mark by mark, paired by the part
  of each mark's id under the target it sits under. At nothing the marks are the marks handed in, and
  at one the walking group is at nothing with the group arrived at standing at its own opacity, which
  shows nothing because the two are coincident there. A paired mark's style walks with its geometry:
  the fill colour, the stroke colour, the stroke width, the opacity and the clip all reach the
  partner's, a fill or a stroke only one of the pair carries walks its own alpha, and a gradient, a
  winding rule and a dash are the first mark's until half the span and the second's after. A paired
  text mark walks its anchor and its size and its string changes once, at half the span.
- `countTo(target, from, to, write)` — a number ticking from one value to another, written into a
  text mark. How the value is written is the caller's, so a count of a length and a count of a
  population can round differently.
- `indicate(target, options)` — swelled and settled, to point at something without moving it. Each
  of the mark's own colours is walked towards the colour named and back again.
- `IndicateOptions` — `AboutOptions`, plus:
  - `factor` — how big it gets at the middle of the span.
  - `colour` — the colour it is walked towards, reached at the middle of the span. A mark part of
    the way there carries no name, so it paints the mixed channels rather than following a theme.
- `flash(target, options)` — rays out from a point and gone, for a moment a reader is meant to
  look at.
- `FlashOptions` — what a flash takes.
  - `stroke` — how the rays are drawn.
  - `at` — where it flashes from, the middle of the box round the marks unless named.
  - `rays` — how many there are.
  - `reach` — how far the far end of a ray reaches at the widest, in figure units. Twice the
    distance from the middle of the box to its corner unless named, so the rays sit outside the
    marks they point at.
  - `inner` — where the near end of a ray sits, as a share of the reach.
- `write(target, options)` — written on: a path drawn from its start and a string uncovered from its
  near edge, one mark under the target after another. A typeset rule therefore writes glyph by glyph
  where `draw` writes every glyph at once.
- `WriteOptions` — what a write takes.
  - `across` — how far the sweep runs across a text mark, in figure units. It is given rather than
    measured because nothing here measures a string, and a text mark under a write that names no run
    fades instead.
  - `covers` — how much of the span each mark's own drawing takes, as a share of it. An even share
    unless named, so the marks abut rather than overlap.
- `wiggle(target, options)` — a swell and a rock about a point, for a figure that needs a mark
  noticed without moving it. Both are at nothing at both ends of the span, so the marks are returned as
  the geometry they went in as.
- `WiggleOptions` — `AboutOptions`, plus:
  - `factor` — how big it gets at the widest of the swell.
  - `angle` — how far it rocks either way, in radians.
  - `rocks` — how many times it rocks over the span, rounded to a whole number so the turn ends
    where it began.
- `wave(target, options)` — a hump travelling across a shape, pushing the points it reaches. It
  moves the control points a path is made of rather than resampling it, so a shape drawn with few
  pieces shows a coarser wave than one drawn with many.
- `WaveOptions` — what a wave takes.
  - `direction` — which way a point is pushed, up unless named.
  - `amplitude` — how far the furthest point is pushed, in figure units.
  - `covers` — how much of the crossing the band covers at once, as a share of it.
- `showPassingFlash(target, options)` — a light travelling the length of a path and gone. A text mark
  carries no path for it to run along and is passed over.
- `PassingFlashOptions` — what a passing flash takes.
  - `stroke` — how the light is drawn.
  - `covers` — how much of the path the light covers at once, as a share of the path's own length.
- `circumscribe(target, options)` — a shape drawn round something and then let go. The first half of
  the span draws it on and the second half fades it, so one span is the whole gesture.
- `CircumscribeOptions` — what it takes.
  - `stroke` — how the shape is drawn.
  - `around` — `box`, or the `ellipse` through the same four sides.
  - `padding` — how far outside the box it sits, in figure units.

## The timeline

- `Timeline` — the animations a figure plays and when. Every method returns a new timeline rather
  than changing this one.
  - `Timeline.empty()` — a timeline with nothing in it.
  - `Timeline.of(spans, duration)` — a timeline from spans already compiled, which is what a figure
    read from a file carries. The duration is given rather than read off the spans, since a figure
    that waits at the end runs past the end of its last one.
  - `play(entry, seconds, options)` — one change over a span of that length.
  - `together(entries, seconds, options)` — several changes over one span, which is how two
    nodes move at once.
  - `stagger(entries, seconds, options)` — a row of changes, each starting a gap after the one
    before and each running the same length.
  - `wait(seconds)` — a gap before the next entry.
  - `at(marks, seconds)` — the marks as every span leaves them at a time. A span that has not
    started is applied at 0 and one already finished is applied in full. That is what makes
    this a function of time rather than a record of what has been played. View entries are
    skipped, since they change no mark.
  - `extentAt(extent, seconds)` — the extent as every view entry leaves it at a time, starting from
    the one given. A timeline with no view entry returns the extent it was given.
  - `spans` — the spans it holds. `duration` — how long the whole timeline runs.
- `Entry` — what one entry changes: an `Animation` over the marks, or a `ViewChange` over the view.
- `Span` — one entry: its `entry`, the seconds it runs `from` and `to`, and the `curve` pacing
  it.
- `PlayOptions` — what playing one change takes.
  - `curve` — how the change is paced. Still at both ends unless a figure says otherwise, because a
    move that starts and stops abruptly reads as a jump.
  - `after` — seconds after the previous entry finished. A negative wait overlaps this animation
    with the one before it.
- `StaggerOptions` — `PlayOptions`, plus:
  - `gap` — seconds between one change starting and the next. A quarter of each change's own length
    unless a figure says otherwise, so a row overlaps rather than running one at a time.

## The figure

- `Figure` — the whole picture.
  - `extent` — how much of the world it shows, fixed or a function of the surface and the clock.
  - `fit` — `contain` or `cover`.
  - `scene` — the tree, either fixed or rebuilt from the clock, the sampled track values and the
    frame it is drawn in.
  - `tracks` — the keyed values the scene reads.
  - `timeline` — the animations it plays.
  - `duration` — overrides the timeline's own length, for a figure that should hold after its last
    animation finishes.
  - `still` — the one time a reader who asked for reduced motion is shown. Every figure names it,
    because a figure stopped at zero often explains nothing.
  - `loop` — whether it ends where it began, which a recording can loop without a jump. `isLoop` is
    what holds that rather than trust.
  - `insets` — the second views of the figure drawn into rectangles of its own frame.
  - `painters` — the painters that may draw it. Left out, every painter may.
  - `inputs` — the tracks a reader may hold, each an `Input` taken by a press on one mark.
- `PainterName` — `svg`, `canvas` or `gpu`, which is the name a figure turns a painter away with. The
  three differ in what they can meet rather than in what they draw: only a card resolves a depth per
  pixel, and the other two meet the same rule by cutting the geometry.
- `PAINTER_NAMES` — the three of them, in that order.
- `painterRefusal(figure, painter)` — the sentence the figure turns that painter away with, or
  nothing where it may draw. A figure naming no painters names every painter.
- `TrackValues` — every sampled value by name, which is what a scene function is handed.
- `FigureRecord` — a whole figure written as data: the `extent` as an `ExtentRecord`, the `fit`, the
  `scene` as a `NodeRecord`, its `tracks`, the `timeline` as a `TimelineRecord`, the `duration`, the
  `still` time, the `loop` flag, its `insets` as `InsetRecord`s, its `painters`, and its `inputs` as
  `InputRecord`s. `extent`, `scene` and `still` are required and the other eight are optional, which
  is what `Figure` itself holds.
- `InputRecord` — an input written as data: its `track`, its `mark`, its `motion` as a
  `MotionRecord`, and its `reach`. `checkFigure` refuses an input naming a track the figure does not
  carry, with the path of its `track`.
- `MotionRecord` — a motion written as data, which is `Motion` with the path of `along` written as a
  `PathRecord`. That path is read once with no track values, so a track read inside an input is
  refused by `checkFigure`, and a `drag` whose `across` has no length is refused with it.
- `resolveFigure(record)` — the figure a record describes. The scene is read again at each time with
  the sampled track values as its bindings, so a scene a track drives stays a record rather than a
  closure. An animation's parameters are read once, since a figure carries one timeline and every
  time reads that same one.
- `FigureFile` — what a file holds: the `format` version the figure is written in, and the `figure`
  itself. Nothing else is in the envelope.
- `FIGURE_FORMAT_VERSION` — the version of the format this package writes and reads, which is 2.
- `writeFigure(record)` — a figure as the text of a file, ending in a newline. The keys of every
  object are written in sorted order, so the bytes are a function of the figure rather than of the
  order its fields were built in. A field that is absent is left out rather than written as null. A
  number that is not finite, a hole in a list, a null and a function are each refused with the path
  of the field named. What is written is a `FigureRecord` and never a `Figure`, since a figure's
  scene may be a closure and no reading recovers one.
- `checkFigure(value)` — a value held to the shape of a figure and returned as one, or refused
  with the path of the field from the figure down, `scene.children.2.at.x` rather than `x`. A
  required field that is absent, a field of the wrong type, a kind the format has no form for and a
  field a kind does not carry are each refused. Two rules it checks are not about shape: a span whose
  `to` is before its `from`, and an expression naming a track the figure does not carry. What it
  returns is the value it was given rather than a copy, so a reader parses once and draws what it
  parsed.
- `readFigure(text)` — the figure a file's text describes. The version is read before anything else,
  and a version this package does not read is refused with both numbers in the sentence. Text that
  is not a JSON document, a document that is not an object, a file with no `format` and a file with
  no `figure` are each refused with what was found. What it parsed goes through `checkFigure`, so a
  field of the wrong shape is refused with its path before anything is drawn.
- `marksAt(figure, seconds, aspect, painter, held)` — the marks a figure shows at a time. A tapered stroke is
  turned into its filled outline after the timeline has run, so an animation that trims a path trims
  the centreline and the outline follows it. The aspect is the shape of the surface the marks are
  headed for, and it is what a scene placing a mark against the frame is answered from: the extent
  the figure declares, resolved at that aspect. A figure whose declared extent is already an extent
  has the same frame at every aspect and may be asked with none, and a figure whose declared extent
  is a function has no frame without one, so a `frame` expression under it is refused with the
  measure named. The painter is who is asking, and a figure that does not name it refuses rather than
  handing back marks that painter would draw wrongly. A caller naming none is not asked. The held
  values are the tracks a reader is holding, by name, and each replaces what its track's keys give
  at that time. A held name no track of the figure carries is refused by name. Left out, every track
  reads its keys.
- `extentAt(figure, seconds, aspect, held)` — how much of the world a figure shows at a time, after its
  view entries. The extent a figure declares is the base those entries are folded over rather than
  the answer, so this is the call that says where the frame is. A scene placing a mark against the
  frame is not answered from here. It reads the extent the figure declares, since a view that
  follows something reads the marks and a scene reading this answer would be asking for what is
  being built.
- `viewAt(figure, seconds, width, height, held)` — the matrix a painter needs at a time, in one call. A
  figure whose view moves has to be asked for its extent at the time its marks were asked for.
  Writing that as two calls has two chances to pass different times.
- `durationOf(figure)` — how long a figure runs, which is its own duration where it names one and
  its timeline's otherwise.
- `figureTime(figure, seconds)` — the figure's own time at a moment of a recording or a playback. A
  figure that declares itself a loop wraps by the remainder, so a recording twice its length plays it
  twice, and one that does not holds its last picture.
- `isLoop(figure, tolerance, aspect)` — whether a figure declaring itself a loop actually is one.
  The comparison is by tolerance, because the sine and cosine a figure is built from are not
  specified to the last bit and differ between engines. The aspect is passed to both readings, so a
  figure whose marks answer to the frame is compared against itself at one shape.
- `sameMarks(one, two, tolerance)` — two lists holding the same marks in the same order, to a
  tolerance.

## Inputs

An input is a track a reader may hold, taken by a press on one named mark. The functions here are
pure. The listeners, and the record of what is held between frames, are the consumer's, since the
consumer owns the loop that plays the figure.

- `Input` — one track a press may take.
  - `track` — the track a reader holds while the input is taken.
  - `mark` — the mark a press takes the input on, by id or the front of one, the rule an animation
    target follows.
  - `motion` — how a pointer moves the value while the input is taken, as a `Motion`.
  - `reach` — how far outside the mark a press may land and still take the input, in figure units.
    Left out, it is 0.
- `placeAt(figure, seconds, width, height, pixel, held)` — the place in the figure's own units that
  a pixel of the surface shows. It inverts the matrix `viewAt` returns for the same arguments, so a
  view that follows a mark is undone where it had moved to. A matrix that collapses the plane has no
  inverse, and nothing is returned for it.
- `inputAt(inputs, marks, place)` — the input a press at a place takes, or nothing. The marks are
  searched from the last drawn to the first, the painter's algorithm read backwards, so where two
  marks overlap the one on top takes the press. A fill covers the inside of its path under the
  nonzero rule. A stroke covers half its width either side of its open path, so the chord that would
  close an open curve takes no press. A text mark takes no press.
- `Motion` — how a pointer moves the value of a held track, by one of three kinds.
  - `{ kind: 'along', path }` holds the fraction of the path's length at its point nearest the
    pointer, which is `fractionNearest`.
  - `{ kind: 'drag', rate, across }` holds the value at the press plus `rate` for each figure unit
    the pointer has travelled in the direction `across` since the press. The travel is the dot
    product of the pointer's movement with `across` scaled to length 1. Left out, `across` is x.
  - `{ kind: 'around', rate, centre }` holds the value at the press plus `rate` for each turn the
    pointer has swept anticlockwise about `centre`. The angle swept is the signed angle between the
    press and the pointer as seen from the centre, which lies between minus and plus half a turn. A
    consumer that moves the press to the pointer after each reading adds up a sweep of any length.
- `Press` — where a press landed, as `place`, and the value its track read there, as `value`.
- `heldFrom(motion, press, pointer)` — the value a pointer at a place holds its track at, for a
  press taken at another.

## Insets

An inset is a second view of the same figure, magnified and drawn into a rectangle of the frame,
which is what `ZoomedScene` is in Manim. It reads the marks the figure has already built rather than
building the tree again, so what it shows is the picture at that time and not a second picture that
could disagree about it. The border and the ground behind one are the figure's own marks, since a
frame round a picture is a shape.

- `Inset` — one such view.
  - `shows` — how much of the figure it shows, in the figure's own units, which is the same kind of
    `Extent` the figure itself declares.
  - `into` — the `Bounds` of the frame it is drawn into, in the figure's own units.
  - `fit` — `contain` or `cover`, whether what it shows is held inside that rectangle or fills it.
  - `view` — one `ViewChange` its own extent is put through, applied in full at every time, so an
    inset follows a mark or frames a group by the forms a timeline already carries. There is no span
    and no easing, because an inset that eased into following would show the wrong part of the
    picture while it caught up.
  - `name` — what every mark of the inset has its id begin with, which is what keeps the inset's copy
    of a mark from colliding with the mark itself. `inset` unless named.
  - `hides` — the marks the inset leaves out, named the way an animation names its target. What it is
    for is the panel an inset is drawn on: an inset over the part of the picture its own border and
    ground sit in would magnify them and paint a picture of itself.
- `insetMarks(marks, inset)` — the marks of one inset, given the marks a figure draws. Each one is
  magnified and clipped to the inset's rectangle, and one whose whole reach falls outside it is left
  out. A mark already carrying a clip keeps it, magnified and then cut down to the rectangle. An
  inset with a `cornerRadius` gives each mark the rounded rectangle as its path clip, intersected with
  any path clip the mark already carried.
- `insetMatrix(shows, into, fit)` — the matrix taking what an inset shows onto the rectangle it draws
  into. There is no flip here, unlike `viewMatrix`: both rectangles are in the figure's own units and
  count upward the same way.

## Frames

- `FrameStep` — how far apart the frames are: `fps`, a rate, or `frames`, a count spread over the
  whole figure. A recorder plays at a fixed rate; a strip fits a fixed number of pictures across a
  page. Its optional `seconds` is how long the walk runs where that is not the figure's own length,
  and a walk past the end reads the figure through `figureTime`.
- `FramesOptions` — a `FrameStep`, plus the `width` and `height` of the surface the view is built
  for.
- `frameTimesOf(figure, step)` — the times a walk reads, which a recorder needs before it has drawn
  anything to say how far along it is. A walk stops strictly before the duration, so a figure that
  loops never returns its own first frame twice. It is `walkTimesOf` with the figure's duration
  as the span.
- `walkTimesOf(step)` — the times a walk over `step.seconds` reads, with no figure behind it. At a
  rate the count is `max(1, round(seconds · fps))`, so 1.999 seconds at 30 is 60 frames where a floor
  would give 59, and the last of them starts before the span ends.
- `framesOf(figure, options)` — a figure walked at a fixed step, a frame at a time. Frames are returned
  one at a time, since ten seconds at sixty a second is six hundred frames of every mark a figure
  draws.
- `Frame` — one moment read whole: its `index` in the walk, the `seconds` it was read at, its
  `marks`, and the `view` built at that same time.

## Triangles

- `trianglesOf(path, options)` — a filled path as triangles, three corners to a triangle, in the
  picture's own units. The path is flattened to a tolerance and each ring is cut by ear clipping, the
  published technique for a simple polygon. A ring whose inside the rule calls empty is a hole, and a
  hole is joined into the ring around it by the shortest bridge that crosses no edge. A ring that
  crosses itself has no ear to cut at some point in the walk, and what is left of it is dropped.
- `strokeTrianglesOf(path, stroke, options)` — a stroked path as triangles, in the picture's own
  units. The stroke is widened into the outline it covers and that outline is cut like any other
  fill, under the nonzero rule whatever rule the mark's own fill carries. A dash is drawn solid,
  since nothing here turns a dash into geometry. A subpath with no length under a butt cap has no
  triangles, which is the SVG specification's rule.
- `TriangleOptions` — the `tolerance` a curve is flattened to, in the picture's own units, and the
  `rule`, `nonzero` or `evenodd`, which is the one the mark's own fill carries.
- `clipTriangles(corners, box)` — a list of triangles cut back to a rectangle. A clip is a rectangle
  and a card's renderer may name no scissor test, so the rectangle is cut into the geometry by
  Sutherland and Hodgman's algorithm, which clips a convex polygon against four half planes in turn.
  A triangle cut against them leaves a convex polygon of up to seven corners, which is a fan of
  triangles. A rectangle given either way round on either axis names the same box.
- `clipTrianglesToPath(corners, clip, options)` — a list of triangles cut back to a closed path. The
  path is cut into triangles under the nonzero rule at `options.tolerance`, and each triangle of the
  list is cut against each of those by the same Sutherland and Hodgman step, since a triangle is
  convex. A pair whose boxes miss is skipped before any cut.
- `triangleArea(corners)` — how much area a list of triangles covers, which is what a triangulation
  is held to.
- `readFont(bytes)` — a TrueType file read into the `Font` a label is drawn from. The tables read are
  the ones a label needs: `head` for how many units an em is divided into, `maxp` for how many glyphs
  there are, `cmap` for which glyph a code point is, `hhea` and `hmtx` for how far the pen moves after
  each one, and `loca` and `glyf` for where each outline sits. A file whose version word is neither
  TrueType's nor `true` is refused by name, and so is a missing table.
- `Font` — the `unitsPerEm` a glyph's coordinates are measured in, the `glyphCount`, the `ascent` and
  `descent` of a line as positive numbers of font units, the `xHeight` and `capHeight` a baseline is
  placed against, `glyphFor(codePoint)` and `advanceOf(glyph)`, and the `bytes` and `outlines` a
  glyph reader takes.
- `shippedFont()` — the typeface this package carries, which is Noto Sans subset to Latin-1 and the
  punctuation a figure writes, 15,148 bytes over 205 glyphs under the SIL Open Font License 1.1. The
  bytes are behind a call rather than an import at the top of a file, so a consumer who never draws a
  label never fetches them, and one reading is held however often it is asked for.
- `glyphPath(font, glyph)` — one glyph's outline as a path, in font units with y counting up the way
  the table writes it. A `glyf` outline is a quadratic B-spline and every path here is cubic, and the
  conversion is exact: a quadratic from P₀ through control Q to P₂ is the cubic with controls
  P₀ + (2/3)(Q − P₀) and P₂ + (2/3)(Q − P₂), which is the same curve at every parameter. Two control
  points in a row imply the point halfway between them, a contour of control points alone starts
  halfway between its last and its first, and a composite glyph is its components read and placed
  under their own two-by-two transforms. A glyph with no outline gives an empty path, which is what a
  space is.
- `textAdvance(font, text)` — how far the pen walks across a label, in font units, which is its
  glyphs' advances summed. There is no kerning in it and none in the shipped subset, which is what
  lets a browser setting the same font with its kerning off put the same label in the same place.
- `textWidth(font, text, size)` — the same walk in the figure's own units, at the size the label is
  written at. A size is the em, so a label at twice the size is twice as wide.
- `outlineText(mark, font)` — one `TextMark` as the `PathMark` its glyphs draw, or nothing where the
  label draws no shape. The pen starts at the anchor and `align` moves it back by half the width or
  by the whole of it; `baseline` drops it by a metric the font declares, nothing for `alphabetic`,
  half the x-height for `middle` and the cap height for `hanging`. The glyphs keep the direction the
  font gave them, since a font counts y up from the baseline and so does a figure. The mark's `family`
  and `weight`
  are what a page's own painter reads and neither reaches this: the shipped typeface is the one face
  a card has, so a label naming another family is drawn in it rather than left out.
- `textOutlines(marks, font)` — every mark with its labels turned into the shapes that draw them, in
  the order they were painted, the way `outlinedMarks` turns a tapered stroke into its fill. A label
  that draws no shape is left out rather than kept as an empty path.
- `gpuFrame(marks, view, options)` — a list of marks as `@altpsyche/engine`'s own `FrameGraph`, which
  is a value rather than a drawing. The geometry is triangles in clip space and the shade is a colour
  per vertex, so a mark's opacity is in its alpha and its clip is in its triangles, and the whole
  frame is one draw whose triangles sit in the order the marks were painted in. That order is what
  carries depth, since a figure has none. The picture is drawn into a colour attachment of the
  painter's own at four samples to the pixel and resolved into the texture the frame presents, because
  a pass drawing straight into the frame the reader sees keeps one sample and may name no blend. The
  WGSL is the authored truth and a baked GLSL pair sits beside it, so `resolve` answers WebGPU where
  it is offered and WebGL 2 otherwise. Nothing here touches a device and nothing imports the engine at
  run time.
- `GpuFrameOptions` — the `width` and `height` in pixels that clip space is worked out against, the
  four channels the frame `clear`s to, and the `tolerance` and `rule` of `TriangleOptions`.
- `GpuFrame` — the `frame` the engine draws, how many `triangles` it is, how many `bytes` of vertex
  data it carries, and the id of every mark it `refused`: a text mark, which a card has no vocabulary
  for, and a dashed stroke, which is widened solid.

## Painters

All three painters read the same list of marks and the same view matrix, so a picture on a page, a
picture in a recording and a picture on a card are the same picture.

- `gpuSurface(canvas, options?)` — a card with a renderer on it, or nothing where no backend can
  draw one. It loads `@altpsyche/engine` with `await import()`, so a consumer who never draws on a
  card never loads a renderer. The engine's door hands out a renderer for a backend the caller has
  already chosen, so the choosing is here: a device is asked for, the two backends' capabilities are
  read off what came back, and the engine's own `resolve` answers which one draws. Making a renderer
  is asked for once and drawing per frame, since a renderer compiles shaders and owns card memory.
- `GpuSurfaceOptions` — the four channels each frame `clear`s to, the `tolerance` a curve is flattened
  to, a `backend` where the caller has already chosen one, `onRefused` for the engine's own words
  when it turns a frame down, and the `device` to draw with where the caller already holds one. Left
  out, and where the backend is not WebGL 2, the surface asks for a device itself and destroys it on
  `dispose`. `onLost` is called once when the card goes, with a `GpuLoss`, and never after `dispose`.
  `pixelsOnly` states that the surface is only read, through `pixelsGpu` or `painterGpu`, so nothing
  is drawn on its canvas. Left out, every frame is drawn on the canvas, which is what a canvas shown
  on a page needs: `paintGpu` on a `pixelsOnly` surface leaves the canvas blank. A browser whose
  WebGPU runs in software refuses a readback once the canvas has been drawn on, so there a surface
  opened without the option cannot be read. Elsewhere it saves one copy a frame. The option exists from
  `@altpsyche/engine` 0.9.0. An older engine ignores it: on WebGPU it draws on a canvas that is in
  the document and leaves any other canvas alone, and on WebGL 2 it draws on every canvas.
- `GpuCanvas` — a canvas named by the parts a renderer reads, its `width`, its `height` and its
  `getContext`, so this package declares no browser library. Its optional `addEventListener` and
  `removeEventListener` are where a WebGL 2 surface hears `webglcontextlost`, whose default it
  prevents so the browser may restore the context. A canvas without them opens all the same and
  reports no lost context.
- `GpuDevice` — a WebGPU device named by the parts this module reads, which a browser's `GPUDevice`
  satisfies, so this package declares no WebGPU library.
- `GpuLoss` — why a surface's card went: `destroyed` or `unknown`, which are the WebGPU device's own
  reasons, or `context` for a lost WebGL 2 context, which gives none. A lost surface draws nothing,
  `paintGpu` and `pixelsGpu` return every mark's id in `refused`, and `pixelsGpu` returns a cleared
  picture of the canvas's size. Neither throws.
- `GpuSurface` — the `backend` the frames go through, the `canvas` they land on, the `device` they
  are drawn with on WebGPU, and `dispose`.
- `paintGpu(surface, marks, view)` — one list of marks drawn on a card, at the size the surface's
  canvas is now. What it returns is a `GpuPainting` rather than a picture, since the picture is on the
  canvas.
- `pixelsGpu(surface, marks, view)` — the same frame drawn and read back as `pixels`, four bytes to a
  pixel, which is what lets a claim about what a device draws be checked against what the SVG painter
  draws.
- `GpuPainting` — how many `triangles` the frame was, and the id of every mark it `refused`.
- `painterGpu(surface, onPainting?)` — a card as a recording's painter, which draws each frame and
  writes the pixels it read back onto the surface the sink is reading. The frame crosses as pixels
  because a WebGPU canvas cannot be drawn into a two-dimensional context and a WebGL 2 one is not
  asked to preserve its drawing buffer. The ground is the clear colour the surface was opened with,
  since the pixels replace what the context held.
- `svgMarkup(marks, view, width, height, options?)` — a whole `<svg>` as text, for a page that has
  not run any script yet. It carries no width or height of its own and only a view box, so the
  element around it sets how big it is.
- `SvgMarkupOptions` — what else `svgMarkup` and `paintSvg` take: a `theme`, a `ground`, a
  `minTextSize`, a `prefix`, and a `font`. Given a `font`, each label's baseline is placed from the
  font's own metrics and written into the `y`, and the kerning is turned off, so a browser lays the
  label out on the advances the outliner walks on and the sheet and a card put the same letters in
  the same places. Left out, the baseline is named to the browser as a `dominant-baseline` and what it means is
  up to the browser: Chrome puts a hanging one 4.4 pixels below this font's declared cap
  height at a 30-pixel em, which is a rule no font states and no other painter can read. Every text size is multiplied by the one factor that brings the
  smallest of them to that size, so the sizes stay in the ratios the figure gave them. The `ground` is
  painted behind the marks as the `background` of the sheet, so the colours land on the ground they
  were measured against wherever the sheet is shown. The `prefix` begins every id written, since an
  id is unique across a document rather than inside one figure, and two figures in one document want
  different prefixes. A gradient is named by the mark that carries it and a clip by its own four
  numbers, since every mark of an inset is cut to the one rectangle and naming that per mark would
  write it once for each of them.
- `SvgTheme` — a `light` and a `dark` colour for each CSS custom property, written into the markup as
  a `<style>` element. A mark painted `var(--ink, #1b1b1b)` takes the value of the ground it is read
  on, and falls back to the colour inside the `var()` where the element is absent.
- `SvgColour` — one colour for each of the two grounds a sheet is read on: a `light` and a `dark`.
  Every entry of an `SvgTheme` is one, and so is the `ground` of `SvgMarkupOptions`.
- `svgElements(marks, view)` — every mark described as an element, in the order they are drawn.
- `SvgElement` — one of those: its `tag`, its `attributes`, the `text` a text element carries, and the
  `children` inside it. A mark is a `path` or a `text`, and the gradients a sheet names are a `defs`
  in front of them holding a `linearGradient` of `stop`s each.
- `paintSvg(into, marks, view, maker, options?)` — the marks put into an element that is already on the page.
  Every child is replaced rather than matched up and patched, since a figure rebuilds its geometry
  every frame and almost every attribute would be rewritten anyway.
- `PaintTarget` — what `paintSvg` draws into: anything with `replaceChildren`.
- `ElementMaker` — what it builds elements with: anything with `createElementNS`.
- `PaintNode` — what those two return and take: anything with `setAttribute`, `textContent` and
  `append`. A gradient's stops and a clip's rectangle each go inside the element naming them, and
  `append` is required rather than optional because a clip path holding no rectangle clips away
  everything that references it: a target that could not hold a child would lose every clipped mark
  rather than lose an effect on one.
- `pathToData(path, view)` — the `d` attribute for a path: a move to the start, a cubic per segment,
  and a close where the subpath joins back.
- `paintCanvas(context, marks, view)` — every mark painted onto a canvas context, in order. Each is
  wrapped in a save and a restore, so a mark that sets an opacity or a dash cannot leak it into the
  mark after it.
- `CanvasLike` — the part of a canvas context this package uses, so a recorder can hand in its own. Its
  `createLinearGradient` is optional, and a context without one paints every mark in its single
  colour. Its `createImageData` and `putImageData` are optional too, and a frame drawn on a card is
  what needs them.
- `CanvasGradientLike` — what a canvas returns for a gradient: anything with `addColorStop`. A
  canvas takes a gradient as an object built from the context rather than as a value written out.
- `ImageDataLike` — a rectangle of pixels: its `width`, its `height` and its `data`, four bytes to a
  pixel and the top row first. A real `ImageData` satisfies it.
- `paintPixels(context, pixels, width, height)` — pixels written onto a canvas as they are. They
  replace what the canvas held rather than being composited over it, which is how a frame drawn on a
  card reaches the canvas an encoder reads.
- `paintFrame(context, frame, options)` — one frame painted whole, ground and marks together. A
  canvas keeps what was drawn on it until something covers it, so a frame with no ground opens on the
  frame before it.
- `SurfaceOptions` — the surface a frame is painted onto: its `width` and `height`, and the
  `background` colour it opens on. A figure drawn over something else leaves the background out,
  since a ground painted over those pixels erases them.

## Recording

- `recordFigure(figure, sink, options)` — a figure painted frame by frame into a sink, which
  returns whatever it was collecting. The walk is `frameTimesOf`, so a recording holds the frames the
  rest of this package counts. A frame that fails cancels the sink rather than finishing it. It is
  `recordFrames` with a fill that paints the figure's frame at each `seconds`.
- `recordFrames(sink, fill, options)` — a walk filled frame by frame into a sink, with no figure
  behind it. The walk is `walkTimesOf` over `options.seconds`, so 1.999 seconds at 30 fills 60
  frames. A fill that fails cancels the sink rather than finishing it.
- `FrameFill` — how one frame of a walk is drawn, taking the sink's `context` and a `WalkTime`. A
  shader that holds no figure is a fill.
- `WalkTime` — where one filled frame falls: its `index` among the frames kept, its `seconds` in the
  recording, its `frame` among every frame filled, and its `clock`, which is `frame / fps`. All four
  count from 0.
- `WalkOptions` — the `fps` the recording plays at, the `seconds` it runs for, and an optional
  `onFrame(index, count)` called once per frame taken. `settle` is a count of frames filled before
  the first kept one and never passed to the sink, each at `seconds` 0, with `onSettle(frame, count)`
  called once per settling frame. The clock carries on from settling rather than restarting, so a
  settle of 300 at 30 frames a second fills the first kept frame at `frame` 300 and `clock` 10.
  `signal` is an `AbortSignal` read before each fill, settling included. Once it is aborted, the sink
  is cancelled once and the recording rejects with the signal's reason.
- `FrameSink` — where a recording's frames go, which is an encoder or anything shaped like one. It
  owns the `context` each frame is painted onto, takes each painted frame with `add(seconds,
  duration)`, hands back its own answer from `finish()`, and may offer a `cancel()` for a recording
  that failed part way. `add` may answer a promise, which is how a recorder waits for an encoder that
  has fallen behind.
- `RecordOptions` — `WalkOptions` with `seconds` optional, plus the `width` and `height` of the
  surface, the `background` each frame opens on and the `paint` each frame reaches the surface by.
  Left out, `seconds` is the figure's own length.
- `FramePainter` — how one frame reaches the surface the sink is reading, taking the `context`, the
  frame and the `SurfaceOptions`. `paintFrame` is one answer and `painterGpu` is another, and it may
  answer a promise, since reading a frame back off a card is asynchronous.
- `Recording` — what a finished recording is: the `frames` taken, the `seconds` it runs for, and the
  `output` the sink returned.
- `videoSink(canvas, options)` — a sink that encodes each frame it is handed and answers the finished
  file as bytes. It loads `mediabunny` with a dynamic import, so a consumer who never records never
  loads it. Encoding needs WebCodecs, which a browser has and Node does not.
- `VideoOptions` — the `fps` the file plays at, the `format`, either `mp4` or `webm`, the `codec`, one
  of `avc`, `hevc`, `vp9`, `av1` and `vp8`, and the `bitrate` in bits a second. Left out, the format
  is MP4, the codec is the one that container usually carries, and the bitrate is the encoder's high
  quality.
- `CanvasSurface` — a canvas named by the parts an encoder reads: its `width`, its `height` and its
  `getContext('2d')`. A real `HTMLCanvasElement` and an `OffscreenCanvas` both satisfy it, and naming
  it here is what keeps this package free of a browser library.

## Annotations

- `arrow(name, from, to, options)` — a line with a head at the far end. The shaft stops where the
  head begins rather than running under it, because a shaft drawn to the point shows through a head
  that is not fully opaque.
- `ArrowOptions` — what an arrow takes.
  - `stroke` — the shaft.
  - `fill` — the head, filled with the shaft's own colour unless a figure asks for another.
  - `head` — how long the head is, in figure units. Four times the shaft's width by default, which
    keeps a head in proportion to its line at any size.
  - `spread` — how wide the head is across its base, against its length.
- `dot(name, at, radius, fill)` — a filled disc, which is what marks a place a line is pointing at.
- `bracePath(from, to, options)` — a curly brace from one point to the other, as one open subpath of
  six pieces. The tip is a corner rather than a smooth turn, which is what says which point of it is
  being pointed at.
- `BraceOptions` — what a brace takes.
  - `depth` — how far the tip stands off the line between the two points, in figure units. A
    negative depth puts the brace on the other side of that line.
  - `curl` — how wide the curl at each end and at the tip is, in figure units. Half the depth unless
    named, and never more than a quarter of the span, since two curls wider than that would cross.
- `brace(name, from, to, content, options)` — a brace with a word on it, placed beyond the tip on
  the far side from the two points. The label is anchored and never measured, because a box sized to
  fit text would be a different box on two machines.
- `BracedOptions` — `BraceOptions`, plus a `stroke`, `fill` and `size` for the label, and its
  `align`, `baseline`, `family` and `weight`.
  - `padding` — how far beyond the tip the label's anchor sits, in figure units.
- `callout(name, at, to, content, options)` — a word attached to a place: a disc on the place, a
  line out to where there is room, and the word at the end of it. The words sit away from what they
  name because a label on top of the picture hides the point the reader was told to look at.
- `CalloutOptions` — the `stroke`, `fill` and `size` it is drawn with, and its `align`, `baseline`,
  `family` and `weight`.
  - `marker` — the disc left on the point being named. Nothing is drawn where this is zero, which is
    what a callout pointing at a moving point needs.

## Matrices

A matrix is drawn from the strings its entries are written as, so a matrix of numbers loads no
typesetter. Each row is a group and each entry is a text node inside it, so `m/rows/1/0` names one
entry and `m/rows/1` names the row containing it.

- `matrix(name, entries, options)` — a matrix placed in a figure: two brackets round a grid of
  entries, each entry centred in a cell of its own. Rows of different lengths are refused, since a
  matrix that is not rectangular has no grid to lay out. An entry is never measured, so a cell is a
  share of the box rather than a width read off the text.
- `MatrixOptions` — the `at` it is centred on, the `width` and `height` of the box it fills, the
  `size` an entry is drawn at, the `fill` and `stroke` it is drawn with, and its `family`, `weight`,
  `align` and `baseline`.
  - `padding` — how far the entries sit inside the box on every side, a tenth of the shorter side
    unless the figure names it.
  - `serif` — how far each bracket's arms reach in across the top and the bottom, the padding
    unless the figure names it.

A table is laid out on column widths the figure gives, for the same reason: nothing here measures a
string. The rules are drawn before the cells, so a word crossing one is what a reader sees.

- `table(name, cells, options)` — a table placed in a figure: one text node per cell, a rule between
  rows, a rule between columns, and a heavier rule under a header row in place of the row rule that
  would sit there. Rows of different lengths are refused, and so is a row longer than the column
  widths the figure gave, since a cell with no column has nowhere to sit.
- `TableOptions` — the `at` it is centred on, the `columns` it is laid out on, the `rowHeight` every
  row is given, the `size` a cell is drawn at, the `fill` and `stroke` it is drawn with, and its
  `family` and `weight`.
  - `rules` — which rules are drawn: `both`, `rows`, `columns` or `none`, and both unless the figure
    says otherwise.
  - `header` — whether the first row is a header. A table of one row has none.
  - `headerWidth` — how wide the header's rule is against an ordinary one, twice unless the figure
    names it.
  - `padding` — how far a cell sits inside its column, half the size unless the figure names it. A
    middled cell ignores it.
  - `align` — how a cell is placed in its column, one value for the whole table or one for each column,
    and `start` unless the figure names it.

## Equations

Typesetting is the one call that loads MathJax, so a figure with no equations in it never reaches
that code. It runs at build time, and what a reader downloads is the outlines it wrote.

- `typesetElement(tex)` — one expression typeset, as the tree the typesetter wrote it.
- `EquationElement` — one node of that tree: its `tag`, its `attributes`, its `children`, and the
  `text` a text element carries.
- `equationOf(root)` — that tree read into the marks and the box a figure can place.
- `equationFromTex(tex)` — the two calls above in the order they are always used in.
- `Equation` — the `marks`, one per glyph, and the `box` they were typeset inside.
- `EquationBox` — `x`, `y`, `width` and `height`, in the typesetter's own units.
- `equationNode(name, equation, options)` — a typeset expression placed in a figure: one shape per
  glyph, fitted inside a box and centred on a point. It fits inside both measurements rather than
  being sized by the height alone. An expression twice as wide as it is tall would otherwise run off
  the sides of a narrow figure.
- `EquationOptions` — what placing an expression takes.
  - `at` — the point it is placed against, in figure units.
  - `align` — `start`, `middle` or `end`, which edge of the expression sits on that point across.
    Two expressions placed at one point by their start keep the part they share in the same place.
  - `width`, `height` — the box it is fitted inside, in figure units.
  - `fill` — the colour the glyphs are painted.
- `glyphToken(id)` — what a mark matches on: its leaf name after the first dash. A mark whose leaf
  carries no dash is not a glyph a typesetter wrote, and it pairs with nothing.
- `matchGlyphs(from, to)` — two typeset expressions paired glyph by glyph, with what neither answers
  kept apart. Marks that are not paths are left out, since a glyph is an outline.
- `GlyphMatch` — what that pairing found.
  - `pairs` — each glyph of the first expression beside the glyph of the second it becomes.
  - `leaving` — glyphs of the first expression that no glyph of the second matches.
  - `arriving` — glyphs of the second expression that no glyph of the first matches.
- `matchMarks(from, to, keyOf)` — two groups of marks paired one to one, by key first and by order
  after, where the key is read off each mark. The kind is part of what is matched on, so a path and a
  text mark carrying one key pair with nothing, and what the key leaves over pairs by order within its
  own kind.
- `MarkMatch` — what that pairing found.
  - `pairs` — each mark of the first group beside the mark of the second it becomes.
  - `leaving` — marks of the first group that no mark of the second answers.
  - `arriving` — marks of the second group that no mark of the first answers.
