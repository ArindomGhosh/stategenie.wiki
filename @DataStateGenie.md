## Usage
`DataStateGenie` provides following annotations:
- `@DataStateGenie`: Applied on data class which contains all the properties which would impact your ui state. This would generate a single data class representing the ui-state.
- `@DataStateConfig`: To provide configuration used by the SymbolProcessor to generate the ui state.

## Use Cases

#### Your Code

```kotlin
import com.arindom.stategenie.annotations.DataStateConfig
import com.arindom.stategenie.annotations.DataStateGenie

@DataStateGenie(
  DataStateConfig(
    name = "Poster",
    errorType = UserThrowable::class,
    isLoadingDefault = true
  )
)
data class PosterDetails(
  val name: String = "",
  val release: String = "",
  val playtime: String = "",
  val description: String? = null,
  val poster: String = "",
  val gif: String = ""
)

sealed class UserThrowable(message: String) : Throwable(message) {
  object NoDataFoundThrowable : UserThrowable("No Data Found")

  data class ApiException(override val message: String) : UserThrowable(message)
}
```

#### Generated Code

```kotlin
import kotlin.Any
import kotlin.Boolean
import kotlin.Int
import kotlin.String

public data class PosterUiState(
  public val loading: Boolean,
  public val error: UserThrowable? = null,
  public val name: String,
  public val release: String,
  public val playtime: String,
  public val description: String? = null,
  public val poster: String,
  public val gif: String,
) {
  public override fun equals(other: Any?): Boolean {
    if (this === other) return true
    if (javaClass != other?.javaClass) return false
    other as PosterUiState
    if(loading != other.loading) return false
    if(error != other.error) return false
    if(name != other.name) return false
    if(release != other.release) return false
    if(playtime != other.playtime) return false
    if(description != other.description) return false
    if(poster != other.poster) return false
    if(gif != other.gif) return false
    return true
  }

  public override fun hashCode(): Int {
    var result = loading.hashCode()
    result = 83 * result + loading.hashCode()
    result = 83 * result + (error?.hashCode() ?: 0)
    result = 83 * result + name.hashCode()
    result = 83 * result + release.hashCode()
    result = 83 * result + playtime.hashCode()
    result = 83 * result + (description?.hashCode() ?: 0)
    result = 83 * result + poster.hashCode()
    result = 83 * result + gif.hashCode()
    return result
  }
}

public fun PosterUiState(): PosterUiState {
  val _posterDetails = PosterDetails()
  return PosterUiState(loading = true,
      error = null,
      name = _posterDetails.name,
      release = _posterDetails.release,
      playtime = _posterDetails.playtime,
      description = _posterDetails.description,
      poster = _posterDetails.poster,
      gif = _posterDetails.gif,
      )
}

public fun PosterUiState.isLoading(): PosterUiState = this.copy(loading = true, error = null)

public fun PosterUiState.updateError(error: UserThrowable): PosterUiState = this.copy(error = error,
    loading = false)

public fun PosterUiState.updateName(name: String): PosterUiState = this.copy(name = name, error =
    null, loading = false)

public fun PosterUiState.updateRelease(release: String): PosterUiState = this.copy(release =
    release, error = null, loading = false)

public fun PosterUiState.updatePlaytime(playtime: String): PosterUiState = this.copy(playtime =
    playtime, error = null, loading = false)

public fun PosterUiState.updateDescription(description: String?): PosterUiState =
    this.copy(description = description, error = null, loading = false)

public fun PosterUiState.updatePoster(poster: String): PosterUiState = this.copy(poster = poster,
    error = null, loading = false)

public fun PosterUiState.updateGif(gif: String): PosterUiState = this.copy(gif = gif, error = null,
    loading = false)
```
