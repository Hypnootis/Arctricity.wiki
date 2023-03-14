# Components
<details>
<summary><h2>NavBar</h2></summary>

>
> ### File
>
>"Nav.jsx"
>
> ### Imports 
>
> { Appbar, Menu } from "react-native-paper";
>
> ### Description:
>
> Navigation bar for the app
</details>
<details>
<summary><h2>MyData</h2></summary>

>
> ### File:
>
> "Data.jsx"
>
> ### Imports:
>
> { DataTable } from "react-native-paper"
>
> { styling } from "./MyTheme"
>
> ### Description:
>
> Navigation bar for the app
</details>
<details>
<summary><h2>Graphs</h2></summary>

>
> ### File:
>
> "Graphs.jsx"
>
> ### Imports:
>
> { Card, Title, Paragraph } from "react-native-paper"
>
> { View } from "react-native"
>
> { styling } from "./MyTheme"
>
> ### Description:
>
> Supposed page for graphs. Cards are only implemented thus far.
</details>
<details>
<summary><h2>HomeScreen</h2></summary>

>
> ### File:
>
> "HomeScreen.jsx"
>
> ### Imports:
>
> { View, Text, Button, StyleSheet } from "react-native"
>
> { styling } from "./MyTheme"
>
> { MyData } from "./Data"
>
> { Graphs } from "./Graphs"
>
> ### Description:
>
> Handles building pages and acts as a middle man for navigation
</details>
<details>
<summary><h2>Main</h2></summary>


>
> ### File:
>
> "Main.jsx"
>
> ### Imports:
>
> { View, Text, StyleSheet } from "react-native-paper"
>
> { NavigationContainer } from "@react-navigation/native"
>
> { createStackNavigator} from "@react-navigation/stack"
>
> "react-native-gesture-handler"
>
> { Theme } from "./MyTheme"
>
> { HomeScreen, GraphsScreen, TableScreen } from "./HomeScreen"
>
> { NavBar } from "./Nav" 
>
> ### Description:
>
> Handles navigation for the app
</details>