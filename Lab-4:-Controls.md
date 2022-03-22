_Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing `git reset --hard origin/lab-3`_

Now that we have created our first component, we want to make it accessible for non-developers, as well. This is where the Storybook's Controls come into play.

## Labs

As of Storybok 6, this feature formerly known as `knobs` has been moved to the `storybook essentials`, meaning
we don't have to install any additional addons. So, without further ado, let's dive into the Controls feature!

As we only have one component so far, the decision for the right component comes pretty easily.

- [x] In your IDE, open the file `src/app/button/button.stories.ts` and go to the `args` section of the file. There,
      we will add some more properties used to access component bindings:

```diff
import {ButtonComponent} from './button.component';

const Template = (args: ButtonComponent) => ({
  component: ButtonComponent,
  props: args
});

export default {
  title: 'Components/Button'
};

export const Default = Template.bind({});

DefaultButton.args = {
-  label: 'Submit'
+  label: 'Submit',
+  bgColor: '#0085FC',
+  fontSize: 13
};
```

Storybook will try and infer the control types from the default value given here. In just a moment, we will take a look
at how this turns out. Before we do that, though, let's define these inputs on the component itself.

- [x] open up `src/app/button/button.component.ts` and add input bindings for `bgColor` and `fontSize`:

```diff
@Component({
  selector: 'app-button',
  templateUrl: './button.component.html',
  styleUrls: ['./button.component.scss']
})
export class ButtonComponent implements OnInit {
  @Input() public label: string;
+  @Input() public bgColor: string;
+  @Input() public fontSize: number;

  constructor() { }

  ngOnInit(): void {
  }

}
```

- [x] lastly, make the required additions in the template file. Open up `src/app/button/button.component.html` and add the
      following contents:

```diff
- <button>{{ label }}</button>
+ <button [ngStyle]="{ 'background-color': bgColor, 'font-size': fontSize + 'px' }">{{ label }}</button>
```

Now, you should be able to see the two new controls in Storybook's UI:

[[lab-4-new-controls.png]]

Once you're done with this step, you'll see that the inferred input types for these controls are not optimal for the content type.
This is why we need the `argTypes` object, to specify control types ourselves.

- [x] Once again, go to `src/app/button/button.stories.ts` and edit the contents as follows:

```diff
import {ButtonComponent} from './button.component';

const Template = (args: ButtonComponent) => ({
  component: ButtonComponent,
  props: args
  props: args,
});

export default {
  title: 'Components/Button'
};

export const DefaultButton = Template.bind({});

DefaultButton.args = {
  label: 'Submit'
  label: 'Submit',
  bgColor: '#0085FC',
  fontSize: 13
};

+ DefaultButton.argTypes = {
+  bgColor: {
+    control: 'color'
+  },
+  fontSize: {
+    control: { type: 'range', min: 8, max: 20 }
+  }
+};
```

After the browser reloads, you should now be able to see a color picker, as well as a range slider in the controls panel.

[[lab-4-control-types.png]]

If you want to see a full list of available controls you can use, head to the [Storybook documentation](https://storybook.js.org/docs/react/essentials/controls).

For the last step, we will now add custom names for the controls, that will override the automatically generated names - just
to make everything more readable.

- [x] Staying in the same file, let's modify `argTypes` one last time:

```diff
import {ButtonComponent} from './button.component';

const Template = (args: ButtonComponent) => ({
  component: ButtonComponent,
  props: args
});

export default {
  title: 'Components/Button'
};

export const DefaultButton = Template.bind({});

DefaultButton.args = {
  label: 'Submit'
  label: 'Submit',
  bgColor: '#0085FC',
  fontSize: 13
};

DefaultButton.argTypes = {
+  label: {
+    name: 'Label'
+  },
  bgColor: {
+    name: 'Background Color',
    control: 'color'
  },
  fontSize: {
+    name: 'Font Size',
    control: { type: 'range', min: 8, max: 20 }
  }
};
```

## Self-Check

- [x] in Storybook, you should see two new controls named `Background Color` and `Font Size`

[[lab-4-finished.png]]

_Hint: if you got lost, you can always check out the corresponding branch for the lab. need the solution, you can reset it by typing executing `git reset --hard origin/lab-4`_
