Welcome to the stategenie wiki!
## Usage

`StateGenie` provides following annotations:
- `@StateGenie`: To define the top level `sealed interface`.
- `@ToState`: To define the individual sub states (`data` and `object`) for the given extensive `sealed class`

## Use Cases
### Standalone State provided with `rootName`

#### Your Code
```kotlin
@StateGenie(
    rootName = "NewUiSate",
)
interface UiState{
    @ToState(
        stateName = "Success"
    )
    val data: String

    @ToState(
        stateName = "Loading"
    )
    val loading: Unit

    @ToState(
        stateName = "Error"
    )
    val error: Throwable
}
```
#### Generated Code
```kotlin
public sealed interface NewUiSate {
  public data class SuccessState(
    public final val `data`: String,
  ) : NewUiSate

  public object LoadingState : NewUiSate

  public data class ErrorState(
    public final val error: Throwable,
  ) : NewUiSate
}
```

### Standalone State provided with `rootName` and `isParcelable`

#### Your Code
```kotlin
@StateGenie(
    rootName = "NewUiSate",
    isParcelable = true
)
interface UiState{
    @ToState(
        stateName = "Success"
    )
    val data: String

    @ToState(
        stateName = "Loading"
    )
    val loading: Unit

    @ToState(
        stateName = "Error"
    )
    val error: Throwable
}
```
#### Generated Code
```kotlin
public sealed interface NewUiSate : Parcelable {
  @Parcelize
  public data class SuccessState(
    public final val `data`: String,
  ) : NewUiSate

  @Parcelize
  public object LoadingState : NewUiSate

  @Parcelize
  public data class ErrorState(
    public final val error: Throwable,
  ) : NewUiSate
}
```

### Standalone State

#### Your Code
```kotlin
@StateGenie()
interface UiState{
    @ToState(
        stateName = "Success"
    )
    val data: String

    @ToState(
        stateName = "Loading"
    )
    val loading: Unit

    @ToState(
        stateName = "Error"
    )
    val error: Throwable
}
```
#### Generated Code
```kotlin
public sealed interface `UiState$Generated` {
  public data class SuccessState(
    public final val `data`: String,
  ) : `UiState$Generated`

  public object LoadingState : `UiState$Generated`

  public data class ErrorState(
    public final val error: Throwable,
  ) : `UiState$Generated`
}
```

### Standalone State provided with `isParcelable`

#### Your Code
```kotlin
@StateGenie(isParcelable = true)
interface UiState{
    @ToState(
        stateName = "Success"
    )
    val data: String

    @ToState(
        stateName = "Loading"
    )
    val loading: Unit

    @ToState(
        stateName = "Error"
    )
    val error: Throwable
}
```
#### Generated Code 
```kotlin
public sealed interface `UiState$Generated` : Parcelable {
  @Parcelize
  public data class SuccessState(
    public final val `data`: String,
  ) : `UiState$Generated`

  @Parcelize
  public object LoadingState : `UiState$Generated`

  @Parcelize
  public data class ErrorState(
    public final val error: Throwable,
  ) : `UiState$Generated`
}
```

### Inherited State 

#### Your Code
```kotlin
interface BaseUIiState<T : Any> {
    @ToState(
        stateName = "Success"
    )
    val data: T

    @ToState(
        stateName = "Loading"
    )
    val loading: Unit

    @ToState(
        stateName = "Error"
    )
    val error: Throwable
}

@StateGenie(
    rootName = "MovieUiState",
)
interface MovieStates : BaseUIiState<List<String>>
```
#### Generated Code
```kotlin
public sealed interface MovieUiState {
  public data class SuccessState(
    public final val `data`: List<String>,
  ) : MovieUiState

  public object LoadingState : MovieUiState

  public data class ErrorState(
    public final val error: Throwable,
  ) : MovieUiState
}
```

### Inherited State with custom states

#### Your Code
```kotlin
interface BaseUIiState<T : Any> {
    @ToState(
        stateName = "Success"
    )
    val data: T

    @ToState(
        stateName = "Loading"
    )
    val loading: Unit

    @ToState(
        stateName = "Error"
    )
    val error: Throwable
}

@StateGenie(
    rootName = "NewUiSate",
    isParcelable = true
)
interface UiState : BaseUIiState<List<String>> {
    @ToState(
        stateName = "LoggedOut"
    )
    val loggedOut: Unit

    @ToState(
        stateName = "foo"
    )
    val foo: Boolean

    @ToState(
        stateName = "bar"
    )
    val bar: String
}
```
#### Generated Code
```kotlin
public sealed interface NewUiSate : Parcelable {
  @Parcelize
  public object LoggedOutState : NewUiSate

  @Parcelize
  public data class FooState(
    public final val foo: Boolean,
  ) : NewUiSate

  @Parcelize
  public data class BarState(
    public final val bar: String,
  ) : NewUiSate

  @Parcelize
  public data class SuccessState(
    public final val `data`: List<String>,
  ) : NewUiSate

  @Parcelize
  public object LoadingState : NewUiSate

  @Parcelize
  public data class ErrorState(
    public final val error: Throwable,
  ) : NewUiSate
}
```