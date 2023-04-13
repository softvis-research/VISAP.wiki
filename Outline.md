## Showcase

![Outline](https://user-images.githubusercontent.com/66885975/231703492-7d6252e1-aa23-43d8-a75e-da9f2968870c.png)

## How to use

The outline feature can be enabled by setting ``outline=true`` in the Features.properties file. After enabling the feature, newly generated models will have an outline around their buildings.

## Limitations

An outline is currently only being generated around boxes. In addition, the outline entity around an element currently has the same ID as the element. This duplication enables seamless integration with the hover controller, but may result in other issues.