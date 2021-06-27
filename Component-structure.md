## What is a component made of?
> Note that when we say component, we mean a logic component like an API or Client

Every component is made of at least 2 things (and 4 files). These are: 
- The logic class of the component itself. 
- The Angular component that represents the UI of the component. 

## The logic of the component
### Ports (nodes)
This is the Typescript class that is in */src/models* folder. Every logic component needs to implement the **IDataOperator** interface that is in */src/interfaces* and extend the **LogicComponent** class. 

Components can also have ports (or nodes) that can be of either input or output type. It is important to keep the property naming convention with these ports, that is *inputPort* for input port and *outputPort* for output port

```typescript
export class LoadBalancer extends LogicComponent implements IDataOperator {
  inputPort: Port;
  outputPort: Port;
}
```
### Options
Every component can have different options that can do different things. Components need options that are or extend type **Options**. These can be things like endpoints etc. To know if something goes to options, tell yourself if it is important that the property will stay the same when you refresh the page. 
```typescript
export class LoadBalancerOptions extends Options {
    type: LoadBalancerType = LoadBalancerType["Layer 7"];
    algorithm: BalancingAlgorithm = BalancingAlgorithm["Round Robin"];
}
```
If you have options like **BalancingAlgorith** that can be one of many given values, you can create enum in the */src/models/enums* folder

### Creating Angular component
After you've created the logic component, it's time to add UI (sometimes Angular components need to implement some logic too)
```sh
$ ng g c board/components <name>
```
#### The template
Every template needs a input tag that represent the title above the component. This element can't be created dynamically so the best you can do is copy/paste it from already made component or from this template: 
```html
<input [style.left.px]="[Logic Component Name].options.X-20"
[style.top.px]="[Logic Component Name].options.Y-20" 
#compTitle type="text" class="component-title" [(ngModel)]="[Logic Component Name].options.title" spellcheck="false">
```

Then there is the component div that visually represents the component. Inside it is icon of component and template with #conn reference that is used to dynamically create ports(nodes).
```html
<div #anchorRef
(mousedown)="handleMousedown($event)"
(click)="handleClick()"
class="anchor component"
[style.left.px]="[Logic Component Name].options.X "
[style.top.px]="[Logic Component Name].options.Y">
    <template #conn></template>
    <div class="img-container">
        <img src="./assets/[icon].svg">
    </div>    
</div>
```
Last part of the template is #options div and #actions div. This is where the options and actions section will go. A lot of inputs are made with [Angular Material](https://material.angular.io/components/categories) components (though most of the styles are then re-made in *styles.scss*). 
#### The component class
The Angular component should extend *OperatorComponent* class that's in */board/components/Shared*. There should also be *@Component* decorator to which you need to pass *queries* object with reference to *#anchorRef* (main component div) and/or *#options* and *#actions* 
```typescript
@Component({
  	selector: 'loadbalancer',
	templateUrl: './loadbalancer.component.html',
	queries: {
		anchorRef: new ViewChild( "anchorRef" ),
		optionsRef: new ViewChild( "options" ),
	},
  	styleUrls: ['./loadbalancer.component.scss']
})
export class LoadbalancerComponent extends OperatorComponent implements OnInit {
...
```
#### The styles
The last file is scss file with styles that apply only to given component. More on that in [Angular styles documentation](https://angular.io/guide/component-styles)

More details on how to create a new component are in [Setting up a new component](https://github.com/honzaap/Systemizer/wiki/setting-up-a-new-component) section.

