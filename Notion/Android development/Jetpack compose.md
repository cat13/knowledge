# compose

  

## compose function

- compose function return nothing.
- name need be pascal case. aka all words capitaple.
- _MUST_ be a noun: `DoneButton()`
- _NOT_ a verb or verb phrase: `DrawTextField()`
- _NOT_ a nouned preposition: `TextFieldWithLink()`
- _NOT_ an adjective: `Bright()`
- _NOT_ an adverb: `Outside()`
- Nouns _MAY_ be prefixed by descriptive adjectives: `RoundIcon()`
- Composables are stateless by default, which means that they don't  
    hold a value and can be recomposed any time by the system, which results  
    in the value being reset. However, Compose provides a convenient way to  
    avoid this. Composable functions can store an object in memory using  
    the  
    `remember` composable. **var something by remember**

1. Make the `result` variable a `remember` composable.

### prieview

The composable function must provide default values for any parameters to preview it

## lifecycle

The UI of your app is initially built from running composable functions in a process called Composition. To indicate to Compose that it should track an object's state, the object needs to be of type [`State`](https://developer.android.com/reference/kotlin/androidx/compose/runtime/State) or [`MutableState`](https://developer.android.com/reference/kotlin/androidx/compose/runtime/MutableState)

**configuration change:** a configuration change is activity completely shut down and rebuild. like rotate screen or phone lacking resource for current app and shutdown other apps.

### retain status between lifecycle change

To save values during recompositions, you need to use `remember`  
. Use  
`rememberSaveable`  
to save values during recompositions AND configuration changes.  

var revenue by remember {mutableStateOf()}

var revenue by rememberSaveable {mutableStateof()}

- remember keyboard
- mutableStateOf
- rememberSaveable

# Design pattern

MVVW

[`StateFlow`](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/) is a data holder observable flow that emits the current and new state updates

The `ViewModel` component holds and exposes the state that the UI consumes. `ViewModel`  
stores the app-related data that isn't destroyed when the activity is destroyed and recreated  
by the Android framework. Unlike the activity instance,  
`ViewModel`objects are not destroyed.