
<!-- Copyright 2015 The Chromium Authors. All rights reserved.
     Use of this source code is governed by a BSD-style license that can be
     found in the LICENSE file.
-->
![Trace Viewer Logo](https://raw.githubusercontent.com/catapult-project/catapult/master/tracing/images/trace-viewer-circle-blue.png)

Trace-Viewer is the javascript frontend for Chrome [about:tracing](http://dev.chromium.org/developers/how-tos/trace-event-profiling-tool) and [Android
systrace](http://developer.android.com/tools/help/systrace.html).

It provides rich analysis and visualization capabilities for many types of trace
files. Its particularly good at viewing linux kernel traces (aka [ftrace](https://www.kernel.org/doc/Documentation/trace/ftrace.txt)) and Chrome's
[trace_event format](https://docs.google.com/document/d/1CvAClvFfyA5R-PhYUmn5OOQtYMH4h6I0nSsKchNAySU/preview). Trace viewer can be [embedded](https://github.com/catapult-project/catapult/wiki/Embedding-Trace-Viewer) as a component in your own code, or used from a plain checkout to turn trace files into standalone, emailable HTML files from the commandline:

```
$CATAPULT/tracing/bin/trace2html my_trace.json --output=my_trace.html && open my_trace.html
```

Its easy to [extend trace viewer](https://github.com/catapult-project/catapult/wiki/Extending-and-Customizing-Trace-Viewer) to support your favorite trace format, or add domain specific visualizations to the UI to simplify drilling down into complex data.

Contributing, quick version
===
We welcome contributions! To hack on this code.

There are two type of tests.

### In the browser

Run http server `$CATAPULT/bin/run_dev_server`. In any browser, navigate to `http://localhost:8003/`

**Unit tests**| **Descripton**
--- | ---
All tests | http://localhost:8003/tests.html
All tests with short format | http://localhost:8003/tracing/tests.html?shortFormat
An individual test suite(such as ui/foo_test.js) | http://localhost:8003/tests.html?testSuiteName=ui.foo
Tests named foo| http://localhost:8003/tests.html?testFilterString=foo

### On command

**Unit tests**| **Description**
--- | ---
All python tests | `$CATAPULT/tracing/bin/run_py_tests`
All tracing tests in d8 environment | `$CATAPULT/tracing/bin/run_vinn_tests`
All tests | `$CATAPULT/tracing/bin/run_tests`

Make sure tests pass before sending us changelist. **We use rietveld for codereview**. For more details, esp on rietveld, [read our contributing guide](https://github.com/catapult-project/catapult/blob/master/CONTRIBUTING.md) or check out the [trace viewer wiki](https://github.com/catapult-project/catapult/wiki/Trace-Viewer-Getting-Started).

Contact Us
===
Join our Google Group:
* [tracing@chromium.org](https://groups.google.com/a/chromium.org/forum/#!forum/tracing)


***********************************************
# Trace-Viewer Coordinate Systems.

## Coordinate Systems

To represent browser content in trace-viewer we need to draw boxes and
pictures created in one browser in the DOM of another browser window.
How does a pixel in the output relate to a pixel in the original browser view?

### Scaling

The snapshot view lives in a quad-stack-viewer DOM element. This is area of
pixels in trace-viewer, for example 685x342 px.

The quad-stack-viewer contains a view-container with a CSS transform. The
transform will zoom (CSS scale), pan (CSS translateX, translateY),
orient (CSS rotateX, rotateY) its contents, a canvas.  Common scale factors
will be 0.1 - 2.0. The transformation is controlled by user inputs.

Internally the canvas has the _world_ coordinates.

The _world_ coordinates completely enclose the boxes we may draw, plus some
padding so the edges of boxes do not sit against the edge of the world. For
example, padding space of .75 times the minimum of width and height may be
added. Since the original browser has a few thousand pixels, the padded world
may be 5-6000 pixels on a side.

The _world_ coordinates are scaled by several factors:
 * _quad_stack_scale_ adjusts the size of the canvas (eg 0.5).
 * _devicePixelRatio_ adjusts for high-res devices (eg 1 or 2),
 * _ui.RASTER_SCALE_, adjusts the size of the canvas. (eg 0.75)

*Do we still need RASTER_SCALE?*

### Translation (origins)

The quad-stack-viewer DOM element is positioned by CSS at some offset in the
document. All of our origins are relative to the top left corner of the
quad-stack-viewer.

The CSS transforms move us from the DOM coordinate system to the world system.
*What is the origin of the canvas in the DOM coordinate system
when the final size of the canvas is less than the element?*

The _deviceViewportRect_ is the visible browser window in _world_ coordinates.
Typically it will be at X,Y = 0,0. Thus the _world_ origin will be eg
-0.75\*3000px , -0.75\*2500px, due to the world padding.


***********************************************
# Making standalone HTML files

If you have a trace file that you want to turn into a html file with a viewer then:

```
sys.path.append(os.path.join(path_to_catapult, 'tracing'))
from trace_viewer_build import trace2html
with open('my_trace.html', 'w') as new_file:
   trace2html.WriteHTMLForTracesToFile(['my_trace.json'], new_file)
```

This will produce a standalone trace viewer with my_trace packed inside.

# Embedding the Easy Way
Running `$CATAPULT/tracing/bin/vulcanize_trace_viewer` will create `$CATAPULT/tracing/bin/trace_viewer_full.html`. That file has all the js, css and html-templates that you need for a standalone trace viewer instance.

In your code, `<link rel="import" href="trace_viewer_full.html">`. Then, to get a trace viewer up, you need to do two things: make the timeline viewer, and make a model and give it to the viewer:
```
    var container = document.createElement('track-view-container');
    container.id = 'track_view_container';

    viewer = document.createElement('tr-ui-timeline-view');
    viewer.track_view_container = container;
    viewer.appendChild(container);

    viewer.id = 'trace-viewer';
    viewer.globalMode = true;
    document.body.appendChild(viewer);
```

With the viewer created, you need to then make a TraceModel:
```
    var model = new tr.Model();
    var i = new tr.importer.Import(m);
    var p = i.importTracesWithProgressDialog([result]);
    p.then(function() {
      viewer.model = model;
    }, onImportFail);

```

Model has a variety of import options, from synchronous import to importWithProgressDialog. And, it
lets you customize the types of postprocessing to be done on the model before it is displayed by the view.

# Configs
Trace viewer has a lot of extra pieces, for domain-specific use cases. By default, trace2html and vulcanize take everything and combine them together. We call this the "full" config. Passing --help to
vulcanize or trace2html will show the current set of configs we support, which maps to
`trace_viewer/extras/*_config.html`. Some of the other configs are smaller, leading to a more compact redistributable.

# Customizing
For more information on how to customize and extend trace viewer, see [Extending-and-Customizing-Trace-Viewer](Extending-and-Customizing-Trace-Viewer)

# Example
See bin/index.html for an example of using the embedding system.


***********************************************
Though there are some concepts hold the same across all trace formats we've encountered, there are an always plenty of domain-specific details to a given expertise area that defy standard treatment.

In trace-viewer, we distinguish between "core" pieces, which are domain-neutral and belong in `trace_viewer/core` and domain-specific pieces, which we are in `trace_viewer/extras`. As such, core/ has a variety of extension points that then extras/ pulls in.

# Importers
TraceViewer is not tied to one specific trace file format: everyone has their own ideal way for getting performance data, storing it, and eventually getting it into the HTML file for viewing. And, since trace-viewer tries to be able to view traces from multiple systems all together, it may not even be possible to get traces into a single file format. Thats fine, as we see it.

The main unit of extension here is the Importer object, `core/importer/importer.html`. To teach trace viewer about a new file format, subclass that importer, then hook it up to `default_importers.html`. Voila, you have the beginnings

When you call TraceModel.import, you pass array of objects. We then run over this array one at a time, then walk through the registered importers looking for one that `.canHandle` that trace. Once it is found, we assign that trace to the importer.

Because some trace formats are container formats, we support sub-traces, where an importer does a bit of processing, then yields another trace that needs more importing. This is, for instance, how we import gzip files.

# Slice Views
The display and storage of slices can be overridden based on their model-level name and category. This allows domain specific customization of that particular type of data. Some keywords to search for are  SliceView.register and AsyncSlice.register.

One way this is used is to customize the display title of a slice. In the trace files and the model, slices with the "net" category are traced with titles that correspond to their probe point. And, the URL of a request is just one of many events in the trace that is discovered quite late in the overall sequence of events. But, when viewing a network trace, the most interesting thing to see is the URL for which a traces corresponds. This transformation is accomplished by registering a custom net async slice, which overrides the `displayTitle` property: this leaves the model in-tact [e.g. exactly as it was traced] but improves on the display.

# Object Views and Types
In Chrome, some of our traces have a complex and massive JSON dump from our graphics subsystem that, when
interpreted exactly the right way, let us reconstruct a view of the page just from the trace.

There are two extension points that make this possible:
- We allow subtypes to be registered for ObjectSnapshots and ObjectInstances. This way you can build up a domain-specific model of the trace instead of having to parse the trace yourself after the fact. See `extras/cc/layer_tree_host_impl.html` for an example.

- We allow custom viewer objects to be registered for Snapshots and Instances. When a user clicks on one, we look for a viewer and use that object instead. See `extras/cc/layer_tree_host_impl_view.html` as an example.


***********************************************
Using Trace Viewer Casually
==================================
 * [[Embedding-Trace-Viewer]] the trace-viewer in your own app.
 * How to [[extend and customize|Extending-and-Customizing-Trace-Viewer]] the trace-viewer to suit your domain

Making Traces
=============
 * [Trace Event Format](https://docs.google.com/document/d/1CvAClvFfyA5R-PhYUmn5OOQtYMH4h6I0nSsKchNAySU/edit?usp=sharing) if you want to generate traces yourself
 * [py-trace-event](https://github.com/natduca/py_trace_event) for generating traces from python
 * [Chrome's trace_event.h](http://src.chromium.org/chrome/trunk/src/base/debug/trace_event.h) if you're in Chrome's ecosystem
 * [ftrace](https://www.kernel.org/doc/Documentation/trace/ftrace.txt) for generating traces on Linux

Note: trace-viewer supports custom trace file formats. Just [[add an importer|Extending-and-Customizing-Trace-Viewer]] to trace viewer for your favorite file format.

Contributing New Stuff
======================
 * Join our Google Groups: [trace-viewer](https://groups.google.com/forum/#!forum/trace-viewer), [trace-viewer-bugs](https://groups.google.com/forum/#!forum/trace-viewer-bugs)
 * Learn how to start: [Contributing](https://github.com/catapult-project/catapult/blob/master/CONTRIBUTING.md)
 * Read the [Trace Viewer style guide](https://docs.google.com/document/d/1MMOfywou2Oaho4jOttUk-ZSJcHVd5G5BTsD48rPrBtQ/edit)
 * Pick a feature from the [tracing wish list](https://docs.google.com/a/chromium.org/document/d/1T1UJHIgImSEPSugCt2TFrkNsraBFITPHpYFGDJStePc/preview).
 * Familiarize yourself with the [[Trace-Viewer's-Internals]] and our [[Trace-Viewer-Components]].


***********************************************
# TraceViewer’s Internals

## Module system

 * Tracing currently uses html imports for modules.
 * We aspire to one-class-per file. Feel free to break up big files as you
encounter them, they exist purely for legacy reasons.

## Tests

 * See unittest.html -- mostly compatible with closure tests
 * See [[/docs/dev-server-tests.md]] for more information

## Components

 * New UI elements should be Polymer components.
 * You will see some old references to tvcm.ui.define('x'). This is our old
approach for building components. Its like polymer, in that you can subclass
the element, but it doesn't use shadow dom or have any templating or data
binding.

## Rough module breakdown

 * *Importers:* load files, produce a model
 * *Model:* stateless, just the data that came from different trace formats
 * *TimelineTrackView:* shows the data in gantt-chart form
 * *Tracks:* visualize a particular part of the model
 * *Selection:* a vector of things in the tracks that the user has selected (counter samples, slices)
 * *Analysis:* provides summary of selection
 * *TimelineView:* glues everything together
 * *ProfilingView:* chrome-specific UI and glue

## Importer notes

 * The importer to model abstraction is meant to allow us to support multiple trace formats

## Model notes

 * The most important concept in the model is a slice. A slice is a range of time, and some metadata about that range, e.g. title, arguments, etc.
 * Model has
     * Processes
         * Counters
             * Counter samples (at ts=0.2s, we had 10mb allocated and 3mb free)
         * Threads
             * Slices (the FFT::compute function ran from 0.7s to 0.9s)
             * AsyncSlices (at 0.2s we started a file read in the background and it finished at 0.5s)
             * CpuSlices (at ts=0.2s we were running on cpu2)
         * CPUs
             * Slices (at ts=0.2 to 0.4 we were running "top")
             * Counters (the clock frequency was 1.2ghz at ts=0.1s)

## Slice
A slice is something which consumes time synchronously on a CPU or a thread. The
canonical example of this would be a B/E event pair. An async operation is also
considered a slice. Things get a bit more murky when looking at instant events.
A thread scoped instant event is a duration 0 slice. Other instant events,
process or global scoped, don't correlate to a thread or CPU and aren't
considered slices.

A flow event, on the other hand, is not a slice. It doesn't consume time and is,
conceptually, a graph of data flow in the system.


## Slice groups

 * When you see the tracing UI, you see lots of things like this:

```
Thread 7:     [  a     ]   [    c   ]
                        [ b ]
```

 * This of visualization starts as a *flat* array of slices:

```
 [{title: “a”, start: 0, end: 1), {title: “c”, start: 1.5, end: 3.5}, {title: “b”, start: 0.5, end: 0.8}[
```

 * We call this a slice group. A slice group can be composed into subRows -- a subRow is an array of slices that are all non-overlapping. E.g. in the thread7 example above, there are two subrows:

```
subrow 1:     [  a     ]   [    c   ]
subrow 2:     [ b ]
```

 * The SliceTrack is built around the idea of visualizing a single subrow. So when you see a thread like thread 7, you’re really looking at 2 !SliceTracks, each of which has its own subrow.

 * We have two slice group types:
     * SliceGroup, for nested data. Used for threads.
         * e.g.  like ( (0,2), (0.1,0.3) )
         * We convert the slices into subrows based on containment.
         * b is considered contained by a if b.start >= a.start && b.end <= a.end
     * AsyncSliceGroup, for overlapping data. Used for async operations.
         * e.g. ( (0, 2), (1, 3) )
         * We convert the slices into subrows by greedily packing them into rows, adding rows as needed when there’s no room on an existing subrow

## Timeline notes

 * Timeline is just an array of tracks. A track is one of the rows in the UI. A single thread of data may turn into 5+ tracks, one track for each row of squares.
 * The core of the Timeline is Slice
 * Panning/zooming state is on the TimelineViewport, as is the grid and user defined markers

## Tracks
### there are three broad types of tracks

 * Building blocks
     * *Container track*
         * A track that is itself made up of more tracks. Just a div plus logic to delegate overall track interface calls down to its children.
     * *CanvasBasedTrack*
         * A track that renders its content using HTML5 canvas
 * Visualizations
     * *SliceTrack:* visualizes an array of non-overlapping monotonically-increasing slices. Has some simple but critical logic to efficiently render even with thousands (or more) slices by merging small slices together when they really close together.
     * *CounterTrack:* visualizes an array of samples values over time. Has support for stacked area charts. Tries to merge samples together when they are not perceptually significant to reduce canvas drawing overhead.
     * *Model tracks:* e.g. ThreadTrack
         * Derives from a container track, takes a timeline model object, e.g. a thread, and creates the appropriate child tracks that visualize that thread

## Selection notes

 * When you drag to select, that creates a selection object by asking every track to append things that intersect the dragged-box to the selection
 * A selection object is an array of hits.
 * A hit is the pairing of the track-level entity that was selected with the model-level entity that that visual thing represents.
 * Eg a thread has a bunch of slices in it. That gets turned into a bunch of subrows that we then turn into !SliceTracks. When you click on a slice in a thread in the UI, the hit is {slice: <the slice you clicked>, thread: <the thread it came from>}.
 * The hit concept exists partly because slices can’t know their parent (see model section for why). Yet, analysis code want to know parentage in order to do things like group-by-thread.

## Analysis code

 * Takes as input a selection
 * Does the numeric analysis and dumps the numeric results to a builder
 * The builder is responsible for creating HTML (or any other textual representation of the results)


