# Module Contract: Storage

**Module**: Storage
**Version**: 1.0.0
**Purpose**: Manages localStorage persistence with graceful degradation and error handling

## Interface

### Public Methods

#### `isAvailable(): boolean`

**Description**: Checks if localStorage is available and functional

**Parameters**: None

**Returns**: boolean - True if available, false otherwise

**Side Effects**: None

**Preconditions**: None

**Postconditions**: Returns storage availability status

---

#### `save(key: string, data: any): Promise<boolean>`

**Description**: Saves data to localStorage with error handling

**Parameters**:
- `key: string` - Storage key
- `data: any` - Data to store (must be JSON-serializable)

**Returns**: Promise<boolean> - True if successful, false otherwise

**Side Effects**:
- Writes to localStorage
- May trigger quota management

**Preconditions**:
- data must be JSON-serializable
- key must be non-empty string

**Postconditions**:
- Data stored if successful
- Error logged if failed

---

#### `load(key: string, defaultValue?: any): Promise<any>`

**Description**: Loads data from localStorage

**Parameters**:
- `key: string` - Storage key
- `defaultValue?: any` - Default value if key not found

**Returns**: Promise<any> - Stored data or default value

**Side Effects**:
- Reads from localStorage
- May trigger data migration

**Preconditions**:
- key must be non-empty string

**Postconditions**:
- Returns parsed data or default value
- Migrations applied if version mismatch

---

#### `remove(key: string): Promise<boolean>`

**Description**: Removes data from localStorage

**Parameters**:
- `key: string` - Storage key to remove

**Returns**: Promise<boolean> - True if successful, false otherwise

**Side Effects**:
- Deletes key from localStorage

**Preconditions**:
- key must be non-empty string

**Postconditions**:
- Key removed from storage if existed

---

#### `clear(): Promise<boolean>`

**Description**: Clears all game data from localStorage

**Parameters**: None

**Returns**: Promise<boolean> - True if successful

**Side Effects**:
- Removes all game-related keys
- Preserves other data if using prefixes

**Preconditions**: None

**Postconditions**:
- Game data cleared

---

#### `getUsage(): StorageUsage`

**Description**: Returns storage usage statistics

**Parameters**: None

**Returns**:
```typescript
type StorageUsage = {
  available: boolean;
  quota: number; // bytes
  used: number; // bytes
  percentage: number; // 0.0 - 1.0
  estimateAvailable: boolean;
}
```

**Side Effects**: None

**Preconditions**: None

**Postconditions**: Returns usage info

---

### Debounced Saves

#### `scheduleSave(key: string, data: any, delay?: number): void`

**Description**: Schedules a debounced save operation

**Parameters**:
- `key: string` - Storage key
- `data: any` - Data to store
- `delay?: number` - Delay in milliseconds (default: 1000)

**Returns**: void

**Side Effects**:
- Cancels any pending save for this key
- Schedules new save after delay

**Preconditions**:
- data must be JSON-serializable

**Postconditions**:
- Save scheduled
- Multiple rapid calls result in single save

---

### Data Migration

#### `registerMigration(fromVersion: number, toVersion: number, migrator: (data: any) => any): void`

**Description**: Registers a data migration function

**Parameters**:
- `fromVersion: number` - Source version
- `toVersion: number` - Target version
- `migrator: (data: any) => any` - Migration function

**Returns**: void

**Side Effects**:
- Adds migrator to registry

**Preconditions**:
- fromVersion < toVersion
- migrator must handle all data fields

**Postconditions**:
- Migrator registered

---

#### `runMigrations(data: any, targetVersion: number): any`

**Description**: Runs applicable migrations on data

**Parameters**:
- `data: any` - Data to migrate
- `targetVersion: number` - Target version number

**Returns**: any - Migrated data

**Side Effects**:
- Applies incremental migrations
- May log migration steps

**Preconditions**:
- data must have version field

**Postconditions**:
- Data at target version

---

## Error Handling

| Error Type | Handling Strategy |
|------------|------------------|
| QuotaExceededError | Clear old data (LRU), compress, retry |
| SecurityError | Graceful degradation to in-memory |
| ParseError | Use default values, notify user |
| TypeError | Reject, log full error details |

## Fallback Hierarchy

1. **localStorage**: Primary storage
2. **sessionStorage**: Fallback (lost on close)
3. **In-Memory**: Final fallback (no persistence)

When primary fails:
```javascript
if (!this.localStorageAvailable) {
  if (this.sessionStorageAvailable) {
    // Use sessionStorage, warn user
    console.warn('Using sessionStorage - data lost on close');
  } else {
    // Use in-memory, warn user
    console.warn('No storage available - learning will not persist');
  }
}
```

## Quota Management

When quota exceeded:
1. Prune old GameSummary entries (keep last 20)
2. Remove low-frequency patterns (<5% confidence)
3. Compress data if possible
4. If still failing, notify user

## Migration Strategy

### Incremental Migrations

```javascript
// Registry
const migrations = {
  1: (data) => {
    // v0 → v1: Add aiLearning structure
    data.aiLearning = { patterns: [], iterations: 0 };
    data.version = 2;
    return data;
  },
  2: (data) => {
    // v1 → v2: Add lastSeen to patterns
    data.aiLearning.patterns.forEach(p => {
      p.lastSeen = new Date().toISOString();
    });
    data.version = 3;
    return data;
  }
};

// Apply
while (data.version < targetVersion) {
  const migrator = migrations[data.version];
  data = migrator(data);
}
```

## Dependencies

- None (browser localStorage API only)

## Performance Requirements

- isAvailable() must complete within 10ms
- save() must complete within 50ms (depends on data size)
- load() must complete within 50ms (depends on data size)
- Debounced saves must not block UI thread

## Storage Keys

| Key | Data Type | Description |
|-----|-----------|-------------|
| `pong_game_state` | LearningData | AI learning data |
| `pong_settings` | object | User settings (optional) |

## Data Versioning

Current version: 3

Migration paths supported:
- v0 → v1 → v2 → v3 (full path)
- v1 → v2 → v3 (from v1)
- v2 → v3 (from v2)

---

**Contract Status**: ✅ Approved for implementation
