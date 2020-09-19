The Dropdown component is a container component that will convert its children into a dropdown component

## Usage
On its own, the Dropdown component has no use. To use it properly you must give it a child component. That child component will be rendered as a dropdown element. Information about child components is also tracked in the redux store. Currently, the Components which use the Dropdown component are the [CreateDropdown](https://github.com/blchelle/collabogreat/wiki/CreateDropdown-Component), NotificationsDropdown, and UserDropdown

### Example Usage
Let's say that as a developer we want to launch the [CreateDropdown](https://github.com/blchelle/collabogreat/wiki/CreateDropdown-Component) component when we click the "Create" button in the [CGAppBar](https://github.com/blchelle/collabogreat/wiki/CGAppBar-Component) component. When we do this, we also want any currently opened dropdowns to close at the same time, so that we don't have multiple dropdowns open at the same time. 

All we have to do in order to accomplish this is to setup a click handler on the button. In the handler all we have to do is use redux to dispatch the action 
```javascript
openModal(ModalNames.CREATE_MODAL, {
    open: true, 
    placement: 'bottom-end', 
    anchorEl: $Anchor$, 
    <CreateDropdown /> 
    }
)
```
Where $Anchor$ is a DOM element that you want to attach the dropdown to. The most common anchor is the button which triggers the launch of the dropdown, in this case, that is the "Create" button