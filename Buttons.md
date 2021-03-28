## Import

```jsx
import { Button } from "cn-react-native-thebase"
```

## Props

| name     | type    | values       | default | description          |
|----------|---------|--------------|---------|----------------------|
| children | string  | -            | ""      | button label         |
| outline  | boolean | true | false | false   | button outline style |
| loading  | boolean | true | false | false   | button loading mode  |

```<Button />``` extends react-native default properties interface, see more details about ```<Button />``` properties here **[react native button](https://reactnative.dev/docs/button)**

## Example

````jsx
<div>
 <Button onPress={() => {console.log("hello world")}}> Normal button </Button>
 <Button loading> Loading button </Button>
 <Button outline> outline button </Button>
</div>
````