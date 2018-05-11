`r-audio` exports a number of React Components falling into the following categories:

- **Base components:** set up context and basic Web Audio functionality. The only public base component is `RAudioContext`.
- **Graph components:** used to compose graphs. They do not provide any Web Audio functionality by themselves.
- **Audio nodes:** wrappers for Web Audio nodes

# Base components

## RAudioContext
Initialises an `AudioContext` and encapsulates one audio graph.

#### Props:
* `debug`: enables debug mode. In debug mode, all contained `RComponents` will render debug HTML.
* `onInit`: a function which is called when the `AudioContext` is initialised. The context is passed to it as the first argument. Useful for inspecting the context/decoding audio on demand.

## RComponent (private)
Base class for all components requiring an `AudioContext`. If a `RComponent` is placed outside an `RAudioContext`, a `ReferenceError` is thrown.

## RAudioNode (private)
Inherits from `RComponent` and manages the lifecycle, connections and updates to an audio node.

#### Props:
* `transitionTime`: if specified, updates to params will be executed as a ramp over the specified time (in seconds). Use an object to specify different times for different params, like so:

```jsx
<RBiquadFilter frequency={220} gain={1.1} transitionTime={ { frequency: 0.5, gain: 0.3 } } />
```

* `transitionCurve`: sets the curve used for ramps an be set either to `linear` or `exponential`.  Use an object to specify different curves for different params.

## RConnectableNode (private)
Inherits from `RAudioNode`. Represents any `RAudioNode` that can be connected *to*. Handles disconnection from parent nodes in a pipeline.

## RScheduledSource (private)
Inherits from `RAudioNode`. Components which wrap nodes inheriting from the `AudioScheduledSourceNode` class in Web Audio inherit from `RScheduledSource`.

# Audio Nodes

These components correspond to non-deprecated `AudioNode`s in Web Audio. Unless otherwise  