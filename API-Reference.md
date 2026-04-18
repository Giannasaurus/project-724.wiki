This document describes the core functions used in the frontend modules of the BIMS system.

Each function includes:
* purpose
* parameters
* return values
* side effects
* usage context

---

## `api.js`

### `checkLogin(username, password)`

| | |
| --- | --- |
| **Description** | |
| **Parameters** | username `string`, password `string` |
| **Returns** | |
| **Side-effects** | |
| **Used in** | |

### `getData(endpoint)`

| | |
| --- | --- |
| **Description** | Fetches data from the backend through the Electron IPC bridge. Acts as a wrapper around `window.electronAPI.getData` |
| **Parameters** | endpoint `string`; an API route, e.g. `` `/residents` ``, `` `/residents/filter?from=0&limit=50` `` |
| **Returns** | `Promise<{ success: boolean, message: string, data: any }>` |
| **Side-effects** | Sends an IPC request to the main process; triggers a network request to the backend server |
| **Used in** | `renderer.js` (`goToPage`), `residents.js` (`attachInhabitantListeners`) after add resident |

### `postData(endpoint, body)`

| | |
| --- | --- |
| **Description** | |
| **Parameters** | endpoint `string`, body `object` |
| **Returns** | |
| **Side-effects** | |
| **Used in** | |

## `residents.js`

### `getPageNumbers(current, total)`

| | |
| --- | --- |
| **Description** | |
| **Parameters** | current `int`, total `int` |
| **Returns** | |
| **Side-effects** | |
| **Used in** | |

### `renderPagination(current, total, onPageChange)`

| | |
| --- | --- |
| **Description** | Displays the look of page navigation using an array of page numbers from `getPageNumbers`. |
| **Parameters** | current `int`, total `int`, onPageChange `function` |
| **Returns** | None |
| **Side-effects** | Updates `#paginationContainer` when on page change. |
| **Used in** | `renderer.js` (`goToPage`) |

### `attachInhabitantListeners({ handleCloseOnBackdrop, addResidentHistoryLog, loadData })`

| | |
| --- | --- |
| **Description** | |
| **Parameters** | handleCloseOnBackdrop `function`, addResidentHistoryLog `function`, loadData `function` |
| **Returns** | |
| **Side-effects** | |
| **Used in** | |

## `history.js`

### `getResidentFullName(resident)`

| | |
| --- | --- |
| **Description** | |
| **Parameters** | resident `object` |
| **Returns** | |
| **Side-effects** | |
| **Used in** | |

### `readResidentHistory(key)`

| | |
| --- | --- |
| **Description** | |
| **Parameters** | key `string` |
| **Returns** | |
| **Side-effects** | |
| **Used in** | |

### `writeResidentHistory(key, history)`

| | |
| --- | --- |
| **Description** | |
| **Parameters** | key `string`, history `object` |
| **Returns** | |
| **Side-effects** | |
| **Used in** | |

### `addResidentHistoryLog(key, resident)`

| | |
| --- | --- |
| **Description** | |
| **Parameters** | key `string`, resident `object` |
| **Returns** | |
| **Side-effects** | |
| **Used in** | |

### `loadHistory(key)`

| | |
| --- | --- |
| **Description** | |
| **Parameters** | key `string` |
| **Returns** | |
| **Side-effects** | |
| **Used in** | |