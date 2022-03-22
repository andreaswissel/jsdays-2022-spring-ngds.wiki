_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-5`_

Next, let’s gain some more practical experience in dealing with components, stories, and controls.

## Lab

### The Input Component

- [x] Run the following command.

```sh
ng g @ngx-storybook/schematics:c input
```

- [x] Add three `@Input()` properties to the `InputComponent` class (`src/app/input/input.component.ts`)

  - `label` of type `string`
  - `placeholder` of type `string`
  - `type` of type `'text' | 'password' | 'email'`

- [x] Add a label (`<label>`) and input field (`<input>`) to the HTML template of the `InputComponent` (`src/app/input/input.component.html`).

  - Bind the content of the `label` element to the `label` input property.
  - Bind the `type` attribute of the `input` element to the `type` input property.
  - Bind the `placeholder` attribute of the `placeholder` element to the `placeholder` input property.

- [x] Try to style input component on your own by extracting the styles from Figma. Let's see if you can apply your newly acquired skills already!

_Alternatively, you can skip this step by copying the following styles and paste them into `src/app/input/input.component.scss`._

<details>
<summary>View solution</summary>
<p>
    
    ```scss
    :host {
     display: flex;
     flex-direction: column;
     font-family: "SF Pro Display", Helvetica, Arial, sans-serif;
     font-size: 13px;
     line-height: 16px;
    }
    
    label {
     font-weight: 600;
     color: #041C31;
     margin-bottom: 8px;
    }
    
    input {
     border: 1px solid #E4E8F3;
     box-sizing: border-box;
     border-radius: 10px;
     padding: 12px;
     outline: none;
    }
    
    ::placeholder {
     color: #9BA1B4;
     opacity: 1;
    }
    ```
</p>
</details>

- [x] Furthermore, try to create your own story with controls for this component.

_Again, you're able to skip this step by copying the following code:_

<details>
<summary>View solution</summary>
<p>
    
    ```
    import { Story } from '@storybook/angular';
    import { InputComponent } from './input.component';

    export default {
      title: 'Components/Input',
      component: InputComponent,
    };

    const Template: Story<InputComponent> = (args: InputComponent) => ({
      props: args,
    });

    export const DefaultInput = Template.bind({});

    DefaultInput.args = {
      label: 'My Label',
      placeholder: 'My Placeholder',
    };

    DefaultInput.argTypes = {
      label: {
        name: 'Label',
      },
      placeholder: {
        name: 'Placeholder',
      },
      type: {
        name: 'Input type',
        control: { type: 'select', options: ['text', 'password'] },
      },
    };
    ```

</p>
</details>

### The Form Group Component

- [x] generate a new component with the Angular CLI:

```sh
ng g @ngx-storybook/schematics:c form-group
```

This will create a new module complete with a component and all the scaffolding.

- [x] add a heading to the form group

We now add input properties to our newly created component. First, add a property for `heading` in `src/app/form-group/form-group.component.ts`:

```diff
import {Component, Input, OnInit} from '@angular/core';

@Component({
  selector: 'app-form-group',
  templateUrl: './form-group.component.html',
  styleUrls: ['./form-group.component.css']
})
export class FormGroupComponent implements OnInit {
+  @Input() heading: string;

  constructor() { }

  ngOnInit() {
  }

}
```

This change also needs to be reflected in the template of the component. So let’s head over to `src/app/form-group/form-group.component.html` and add a `legend` element with the `heading` property, right at the top of the template:

```html
<legend>{{ heading }}</legend>
```

In order to see if our change works, we are going to add a test for this property, as well. In the file `src/app/form-group/form-group.stories.ts` add the following lines:

```diff
export default {
  title: 'Components/Form Group',
  component: FormGroupComponent
};

const Template = (args: FormGroupComponent) => ({
  component: FormGroupComponent,
  props: args,
});

export const Default = Template.bind({});

+ Default.args = {
+   heading: 'This is a heading'
+ };


```

In Storybook, you should now see an unstyled legend-element with the test binding.

[[lab-6-legend.png]]

- [x] add a grid container for the projected content

To layout the projected content, we will add a container element to our component, which creates a CSS grid.
Let’s start with the input properties for the component. The component should accept a numerical `columns`
value and provide a string representing the correct value for the `grid-template-columns` property.
First of all, let’s add an input binding for the `columns` value in `src/app/form-group/form-group.component.ts`:

```ts
  @Input() columns = 2;
```

Then, implement a method to parse a grid columns template from this value. We want the specified amount of columns to take up an equally divided amount of space. The `fr`—or fraction-unit—provides a simple and elegant way to solve this problem:

```ts
  public get columnsTemplate(): string {
    return `repeat(${this.columns}, 1fr)`;
  }
```

Now, we will want to reflect this new feature in the template. So let’s add a bit of HTML to the component’s template in `src/app/form-group/form-group.component.html`:

```html
<div class="form-group" [ngStyle]="{'grid-template-columns': columnsTemplate}">
  <ng-content></ng-content>
</div>
```

This bit of code adds a container for our projected content and at the same time adds a style, rendering our grid columns. However, we can't see the changes in Storybook, just yet. Because we provide Storybook with a specific component, projecting content to that same component isn’t possible in the same story. However, we're able to solve this problem by using a template.

- [x] build a container template in your story

The container template should contain the form group and some projected content. Let's open the `src/app/form-group/form-group.stories.ts` file, remove the `component` assignment and add the template to the story accordingly.

_Hint: As we use other components in the template, we need to import their respective modules first. Make sure to export the components in their modules as well!_

```diff
export default {
  title: 'Components/Form Group',
  component: FormGroupComponent,
+  decorators: [
+    moduleMetadata({
+      imports: [InputModule, FormGroupModule]
+    })
+  ]
};

const Template = (args: FormGroupComponent) => ({
  component: FormGroupComponent,
  props: args,
+  template: `
+      <app-form-group [columns]="columns" [heading]="heading">
+        <app-input [label]="label" [placeholder]="placeholder"></app-input>
+        <app-input [label]="label" [placeholder]="placeholder" type="password"></app-input>
+      </app-form-group>
+  `
});

export const Default = Template.bind({});
```

Under the hood, this will render an Angular component containing the form group, which, in turn, contains two input components.
Also, there are two input bindings that need to be handed over from the container to the actual component.

Lastly, we are going to use Controls to make the `heading` and `columns` values accessible.
_(Note: In Storybook 6, using Controls for bindings in composite components is not yet possible but will be added in the future.)_

```diff
export default {
  title: 'Components/Form Group',
  component: FormGroupComponent,
  decorators: [
    moduleMetadata({
      imports: [InputModule, FormGroupModule]
    })
  ]
};

const Template = (args: FormGroupComponent) => ({
  component: FormGroupComponent,
  props: args,
  template: `
      <app-form-group [columns]="columns" [heading]="heading">
        <app-input [label]="label" [placeholder]="placeholder"></app-input>
        <app-input [label]="label" [placeholder]="placeholder" type="password"></app-input>
      </app-form-group>
  `
});

export const Default = Template.bind({});

+ Default.args = {
+  heading: 'This is a heading',
+  columns: 2,
+  ...DefaultInput.args
+ };
```

In Storybook, you should now see the form group, complete with a heading and two inputs.

[[lab-6-form-group-complete-no-styling.png]]

- [x] add styles for the heading

At last, the styles for the heading need to be added. Just like before, we will take those styles from Figma and alter them ever so slightly. Here's the code from Figma, that needs to go into `legend` selector in `src/app/form-group/form-group.component.scss`:

```scss
font-family: SF Pro Display;
font-style: normal;
font-weight: 600;
font-size: 18px;
line-height: 21px;

color: #000000;
```

To create some whitespace, a `margin-bottom` of `24px` is added, and the `font-family` is changed to reflect all OS’s:

```diff
legend {
-  font-family: SF Pro Display;
+  font-family: "SF Pro Display", Helvetica, Arial, sans-serif;
  font-style: normal;
  font-weight: 600;
  font-size: 18px;
  line-height: 21px;

  color: #000000;

+  margin-bottom: 24px;
}
```

For the grid, we will need to write our own styles. Luckily for us, this is pretty straight-forward. Simply tell the `.form-group` that it should be a grid, and specify a value for the row- and column-gap respectively:

```css
.form-group {
  display: grid;
  grid-column-gap: 24px;
  grid-row-gap: 24px;
}
```

In Storybook, you should now see the inputs organized in a grid.

[[lab-6-solution.png]]

## Self-check

- [x] the `FormGroupComponent` should be visible and contain two inputs.

_Hint: if you got lost, you can always check out the corresponding branch for the lab. need the solution, you can reset it by typing executing `git reset --hard origin/lab-6`_
