# Examples

These examples use generic Go types and functions. Apply the same decisions with the host language's usual control flow and types.

## Put the guard at the side effect

If the rest of the operation still needs to run with a feature disabled, guard only that side effect.

```go
if err := store.Save(ctx, record); err != nil {
    return err
}

if settings.NotificationsEnabled {
    if err := notifier.Send(ctx, record.ID); err != nil {
        return err
    }
}

return nil
```

The function shows that saving and notifying have different conditions. If the operation requires a reliable retry across those two steps, preserve the project's existing delivery or retry mechanism.

## Fetch related data, then map it

```go
projects, err := store.ListProjects(ctx, query)
if err != nil {
    return nil, err
}

ownerIDs := make([]ID, 0, len(projects))
for _, project := range projects {
    ownerIDs = append(ownerIDs, project.OwnerID)
}

ownerNames, err := store.FindOwnerNames(ctx, ownerIDs)
if err != nil {
    return nil, err
}

rows := make([]ProjectRow, 0, len(projects))
for _, project := range projects {
    rows = append(rows, ProjectRow{
        ID:        project.ID,
        Title:     project.Title,
        OwnerName: ownerNames[project.OwnerID],
    })
}
return rows, nil
```

The phases expose the query and mapping. The zero-value lookup above is suitable when a missing owner name is contractually represented by an empty string.

## Fix an omission in place

If a response is missing its already-loaded note, add `Note: record.Note` to its existing named-field construction. Use a mapping helper when several call sites must share the same response contract. A single field omission needs only the local assignment.
