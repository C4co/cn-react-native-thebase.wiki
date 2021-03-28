## Javascript
```
npm install cn-react-native-thebase styled-components
```

## Typescript
If you are using typescript with react-native use:

```
npm install cn-react-native-thebase styled-components
npm install --save-dev @types/styled-components-react-native
```

## First step
Wrap aplication with ```<ThemeProvider/>``` from styled-components

```jsx
import React from "react"
import { THEME_LIGHT } from "cn-react-native-thebase"
import { ThemeProvider } from "styled-components"

export default function App() {
  return (
    <ThemeProvider theme={THEME_LIGHT}>
      {/* Your app */}
    </ThemeProvider>
  )
}
```