# Jetpack Compose & MVVM Reference Patterns

## 1. Immutable UiState + StateFlow ViewModel

```kotlin
sealed interface FeedUiState {
    data object Loading : FeedUiState
    data class Success(val items: List<FeedItem>, val isRefreshing: Boolean = false) : FeedUiState
    data class Error(val message: String) : FeedUiState
}

@HiltViewModel
class FeedViewModel @Inject constructor(
    private val repository: FeedRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow<FeedUiState>(FeedUiState.Loading)
    val uiState: StateFlow<FeedUiState> = _uiState.asStateFlow()

    init {
        refresh()
    }

    fun refresh() {
        viewModelScope.launch {
            _uiState.value = FeedUiState.Loading
            repository.fetchItems()
                .onSuccess { items -> _uiState.value = FeedUiState.Success(items) }
                .onFailure { err -> _uiState.value = FeedUiState.Error(err.message ?: "Unknown error") }
        }
    }
}
```

## 2. State-Hoisted Composable Screen

```kotlin
@Composable
fun FeedRoute(
    viewModel: FeedViewModel = hiltViewModel()
) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    FeedScreen(state = state, onRetry = viewModel::refresh)
}

@Composable
fun FeedScreen(
    state: FeedUiState,
    onRetry: () -> Unit,
    modifier: Modifier = Modifier
) {
    when (state) {
        FeedUiState.Loading -> Box(modifier.fillMaxSize(), contentAlignment = Alignment.Center) {
            CircularProgressIndicator()
        }
        is FeedUiState.Error -> ErrorView(message = state.message, onRetry = onRetry, modifier = modifier)
        is FeedUiState.Success -> LazyColumn(modifier = modifier.fillMaxSize()) {
            items(state.items, key = { it.id }) { item ->
                FeedRow(item = item)
            }
        }
    }
}
```

## 3. Repository With Main-Safe I/O & Room Offline Source

- Expose `Flow<List<Entity>>` directly from Room DAOs so Compose updates reactively.
- Perform network sync in `withContext(ioDispatcher)` and upsert into Room inside `@Transaction` when updating relational tables.
- Always provide stable `key` lambdas in `LazyColumn` / `LazyRow` to prevent unnecessary recompositions and preserve scroll state.
