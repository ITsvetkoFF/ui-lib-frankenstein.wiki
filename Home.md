# UI Libs learning plan

Usually in larger projects people are separating UI components to a folder/package called `ui`. These components become a part of design system and can be developed, tested and even released separately while being consumed by multiple features/projects.

## Writing UI lib is hard!

Example is a [slider](https://github.com/radix-ui/primitives/blob/main/packages/react/slider/src/Slider.tsx) code from Radix UI. This is without styles. And please note all those dependencies

<img width="220" alt="image" src="https://user-images.githubusercontent.com/7273003/208291475-eca5136b-d987-4e17-8675-2183be9fe295.png">

Why is it hard?

There are several things that lib creator should think about:
- DX (dev. experience) - nice API of components
- Accessibility compliance (example of the [doc for slider](https://w3c.github.io/aria/#slider))
- Keyboard navigation (also part of accessibility)
- Z-indexes (example: modal on top of opened dropdown)
- Design system overall (consistent fonts, colors etc.)
- How to release this library for multiple consumers (several sub-projects)
- Handling layout change on resize and on scroll

## Choosing UI library is hard!

[Example of a service](https://component.gallery/components/select/) that allows to choose select library for you 

<img width="1357" alt="image" src="https://user-images.githubusercontent.com/7273003/208292147-f77ec5b7-e119-4905-a309-bf0790dddcfe.png">

(and this list does not include several really nice options!)

## How to approach ui library choice?

### 1. Watch awesome intro about UI Libraries from Theo 

[Video link](https://www.youtube.com/watch?v=CQuTF-bkOgc&t=157s&ab_channel=Theo-t3%E2%80%A4gg)

<img width="886" alt="image" src="https://user-images.githubusercontent.com/7273003/208295756-d6f7786c-d358-4234-9747-0bab5b0ac436.png">


### 2. Check this repo and compare 4 options

```bash
npm install
npm run storybook # to see 4 cases in storybook
npm run build ## to see build size of selected choice (please edit `App.tsx` including only one option at a time)
```