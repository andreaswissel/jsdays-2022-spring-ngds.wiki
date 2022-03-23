_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-4`_

As a finishing touch, let's now add some documentation to the button component.

## Lab

Since Storybook 6, the docs addon is included in the default package.
You should therefore be able to see the `Docs` tab at
the top of the component area.

[[lab-5-docs-added.png]]  

- [x] next, let's signify to Storybook, that this story is associated with a component by adding the following line:

```diff
export default {
  title: 'Components/Button',
+  component: ButtonComponent
};
``` 

_Hint: Storybook might get confused if there's multiple documented components with the same name. 
If you're facing weird behaviour, try to delete the `src/stories` folder._ 

- [x] as for the last step of this lab, let's add some actual documentation to our component:

```diff
import {Component, Input, OnInit} from '@angular/core';
+ /**
+ * Short description about the component.
+ *
+ * ### Long description about the component - this also supports [markdown](https://en.wikipedia.org/wiki/Markdown)!
+ *
+ * **Lorem ipsum dolor sit amet**, consectetur adipiscing elit. Nullam sit amet lectus condimentum, _posuere velit id,
+ * ornare risus_. In vitae ex eu lacus hendrerit elementum non ut massa. ~~Orci varius natoque penatibus et magnis dis
+ * parturient montes~~, nascetur ridiculus mus. `Nullam vehicula lacus felis, ac aliquam nisl malesuada ac`.
+ *
+ */
@Component({
  selector: 'app-button',
  templateUrl: './button.component.html',
  styleUrls: ['./button.component.scss']
})
export class ButtonComponent implements OnInit {
+ /**
+   * The inner text of the button.
+   *
+   * @required
+   */
  @Input() public label: string;
+  /** The background color of the button. */
  @Input() public bgColor: string = '#0085FC';
+  /** The font size button of the button. */
  @Input() public fontSize: number = 13;

  constructor() { }

  ngOnInit(): void {
  }
}
```

The first, long comment serves as the general introduction to this component. You can use markdown and standard HTML to describe
the contents and usage of your component. Also, each method and binding can be provided with a short description.

[[lab-5-docs-completed.png]]

**Bonus level**
Try to add a size property to the `ButtonComponent` own your own. It needs to be added to the component, template and styles. Hint: you can make use of types to let Storybook automagically generate the controls!

**Finished ahead of time?** Feel free to play around with the docs a bit. There's many cool features to explore! :)  For example, refer to [MDX](https://storybook.js.org/docs/angular/writing-docs/mdx) and [Doc Blocks](https://storybook.js.org/docs/angular/writing-docs/doc-block-argstable)

## Self-check

- [x] the docs tab should be visible in Storybook
- [x] the button component should show a description and argsTable - the table at the bottom of the DocsPage listing all inputs/outputs and methods

## ButtonComponent bonus level
<details>
<summary>Solution component</summary>
<div>

```diff
export class ButtonComponent implements OnInit {
  /**
   * The inner text of the button.
   *
   * @required
   */
  @Input() public label: string;
  /** The background color of the button. */
  @Input() public bgColor: string;
  /** The font size button of the button. */
  @Input() public fontSize: number;
+  /** How large should the button be? */
+  @Input() public size: 'small' | 'medium' | 'large' = 'medium';

  constructor() {}

  ngOnInit(): void {}
}
```

</div>
</details>

<details>
<summary>Solution styles</summary>
<div>

```diff
button {
+  &.small {
+    height: 32px;
+  }

+  &.large {
+    height: 48px;
+  }
}
```

</div>
</details>

<details>
<summary>Solution template</summary>
<div>

```html
<button [class]="size" [ngStyle]="{ 'background-color': bgColor, 'font-size': fontSize + 'px' }">{{ label }}</button>
```

</div>
</details>

_Hint: if you got lost, you can always check out the corresponding branch for the lab. need the solution, you can reset it by typing executing `git reset --hard origin/lab-5`_
