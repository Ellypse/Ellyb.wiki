## makeMovable(frame)

Make a frame movable by the user. It will `RegisterForDrag` the frame and hook the `OnDragStart` and `OnDragStop` scripts to make the frame move.

Note that the frame position is not saved.

```lua
Ellyb.Frames.makeMovable(MyFrame)
```

## handleMouseWheelScroll(frame, slider)

Setup the frame so that using the scroll wheel on the frame changes the value of the given slider. Useful for custom scrolling view where the frame itself is not scrollable, but a scrollbar is placed to make the content change according to the scrolling position. It will hook the `OnMouseWheel` script of the frame and set the value of the slider accordingly.

```lua
Ellyb.Frames.handleMouseWheelScroll(MyFrame, MyFrame.Slider)
```