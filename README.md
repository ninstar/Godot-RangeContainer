# RangeContainer

A ScrollContainer that can be controlled by shared Range nodes.

<img src="./examples/range_container/screenshot.svg" alt="Example" width="100%">

## Description

**RangeContainer** expands upon the functionality of [**ScrollContainer**][scrollcontainer] by exposing the focus mode of internal scroll bars, adding options for automatic tweening when a child node gains focus, and allowing it to be controlled by shared [**Range**][range] nodes.

### Key differences from using [**Range.share**][range-share] with a regular ScrollContainer
- Any **ProgressBar**, **Slider** or **TextureProgressBar** assigned to it has its ``page`` and ``max_value`` automatically offset, allowing it to reach its maximum value when a **ScrollBar** reaches the end.
- The ``step`` and ``custom_step`` properties of assigned nodes will not reflect changes made to ``scroll_horizontal_custom_step`` or ``scroll_vertical_custom_step`` (and vice-versa), allowing each node to have its own amount of steps.

## Documentation

Once the add-on is enabled in your project, all relevant information on how to use it can be accessed via <img src="https://github.com/godotengine/godot/raw/master/editor/icons/HelpSearch.svg" width="16px"> **Search Help**.

## Download

Get it from the [latest release][latest] page or from the [Godot Asset Store][page].

[![Asset Store Page](https://github.com/ninstar/gdProject/raw/refs/heads/main/.github/store.svg)][page]

> [!TIP]
> This add-on is also provided as part of a larger collection of Godot add-ons: [github.com/ninstar/**gdProject**](https://github.com/ninstar/gdProject)

[latest]: https://github.com/ninstar/Godot-RangeContainer/releases/latest
[page]: https://store.godotengine.org/asset/ninstar/range-container
[scrollcontainer]: https://docs.godotengine.org/en/stable/classes/class_scrollcontainer.html
[range]: https://docs.godotengine.org/en/stable/classes/class_range.html
[range-share]: https://docs.godotengine.org/en/stable/classes/class_range.html#class-range-method-share