# Grouped Search Results - TYPO3 Find Integration

## Overview

Grouped search results allow you to organize Solr search results by a specific field or query, displaying the first result from each group prominently with a "more" button to expand and show additional results within that group.

## What is Grouping?

Instead of displaying search results as a flat list, grouping organizes results into collapsible groups. Each group represents documents that share a common attribute (e.g., same collection, author, or year range).

**Example:**
```
Collection A
├─ Document 1 (shown by default)
├─ Document 2 (hidden, click "more" to expand)
├─ Document 3
└─ Document 4

Collection B  
├─ Document 5 (shown by default)
├─ Document 6 (hidden)
└─ Document 7
```

## TypoScript Configuration

### Repository Defaults

The shipped grouping setup uses these defaults:

```typoscript
plugin.tx_find.settings.grouping {
    enabled = 1
    field = uid
    limit = 100
    offset = 0
    sort = score desc
    format = grouped
    facets = 0
    truncate = 0
    cachePercentage = 0
    numberOfGroups = 1
}
```

### Basic Setup

Enable grouping in your TypoScript configuration:

```typoscript
plugin.tx_find.settings {
    grouping {
        # Enable grouping
        enabled = 1
        
        # Field to group by
        field = collection_id
        
        # Number of results per group to display
        limit = 5
    }
}
```

### Complete Configuration Example

```typoscript
plugin.tx_find.settings {
    # Standard search settings
    standardFields {
        title = title
        snippet = text
    }
    
    # Grouping configuration
    grouping {
        # Activate/deactivate grouping
        enabled = 1
        
        # Single field grouping
        field = collection_id
        
        # OR use multiple fields (commented out if using single field)
        # fields {
        #     0 = collection_id
        #     1 = document_type
        # }
        
        # Maximum documents per group to retrieve
        limit = 10
        
        # Start offset within groups
        offset = 0
        
        # Sort documents within each group
        sort = title asc
        
        # Calculate total number of groups
        numberOfGroups = 1
        
        # Base facet counts on all matching documents
        truncate = 0

        # Use group-based facet counts (requires a compatible group.field)
        facets = 0
        
        # Cache settings (0-100)
        cachePercentage = 0
    }
}
```

### Field-Based Grouping

Group results by a single Solr field:

```typoscript
grouping {
    enabled = 1
    field = collection_id
    limit = 20
    sort = date_indexed desc
}
```

**Use Cases:**
- Group by `collection_id` - Results organized by collection
- Group by `author` - Results organized by author
- Group by `document_type` - Group by document type (manuscript, book, etc.)
- Group by `year` - Group by publication year

### Multiple Field Grouping

Group by multiple fields hierarchically:

```typoscript
grouping {
    enabled = 1
    fields {
        0 = collection_id
        1 = author
        2 = year
    }
    limit = 15
}
```

This creates nested groups: Collection → Author → Year

### Query-Based Grouping

Group results by Solr queries (e.g., date ranges):

```typoscript
grouping {
    enabled = 1
    queries {
        0 {
            label = Before 1900
            query = year:[* TO 1899]
        }
        1 {
            label = 1900-1950
            query = year:[1900 TO 1950]
        }
        2 {
            label = 1950-2000
            query = year:[1951 TO 2000]
        }
        3 {
            label = After 2000
            query = year:[2001 TO *]
        }
    }
    limit = 10
}
```

## Configuration Parameters Reference

### Core Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `enabled` | boolean | 1 | Enable/disable grouping |
| `field` | string | - | Single grouping field |
| `fields` | array | - | Multiple grouping fields |
| `queries` | array | - | Query-based grouping definition |

### Display Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | integer | 10 | Max results per group to retrieve |
| `offset` | integer | 0 | Start position within group results |
| `sort` | string | - | Sort documents in groups (e.g., `title asc`) |

### Performance Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `numberOfGroups` | boolean | 1 | Include the total group count (`group.ngroups`) |
| `facets` | boolean | 0 | Enable grouped facets (`group.facet`) |
| `truncate` | boolean | 0 | Calculate facets over all matching documents or only the leading document in each group |
| `cachePercentage` | integer | 0 | Query result caching (0-100) |

## Facet Count Semantics and UID Grouping

Solr result grouping and faceting are separate features. `limit` (`group.limit`) controls the number of documents returned per group; it does not cap the number of groups and does not define the facet count.

| Setting | Effect on facet counts |
|---------|------------------------|
| `group.truncate=false` | Regular facet counts are calculated over all matching Solr documents. A UID represented by multiple matching Solr documents can therefore contribute more than once to a facet bucket. |
| `group.truncate=true` | Facet counts are calculated using the most relevant (leading) document in each matching group. Facet values present only on other documents in a group are not counted. This does not limit groups or documents according to `group.limit`. |
| `group.facet=true` | Requests grouped field/range facets based on the first `group.field`; this is distinct from `group.truncate` and may have a significant performance cost. Solr documents that grouped faceting supports field and range facets, but not date and pivot facets. |

`facets` configures `group.facet`; it is not the switch for whether ordinary `facet.field` requests exist. With `facets = 0` and `truncate = 0`, configured facets remain regular per-Solr-document facets.

### UID-Based Facets: Current Limitations and Options

The Kitodo schema shipped in this project declares `uid` as an indexed, stored, DocValues-enabled `IntPointField`. The Kitodo indexer creates a distinct Solr `id` for each logical unit (`uid` plus unit ID), while assigning the same document `uid` to those units; full-text physical units can also be separately indexed with that UID. Multiple Solr documents per UID group are therefore part of the index structure, not merely a theoretical possibility.

The configured facets are `author_usi`, `place_faceting`, `year_faceting`, `collection`, and `type`. Each can overcount distinct UID groups when the same facet term occurs on multiple Solr documents sharing a UID. The indexer sets the top-level `collection` on each logical-unit document, so repeated collection terms within a UID are expected when a document has multiple logical units. The other configured terms may also repeat depending on unit metadata; the first four fields are multi-valued in the shipped schema, and `type` is single-valued per Solr document but can still recur across documents in one UID group. With regular facets, Solr counts matching documents, not distinct UIDs. Filtering a term and then grouping can consequently return fewer UID groups than the facet's document count.

The exact per-term facet counts in the Wanderbücher Störzner index could not be queried in this environment. Thus, the known index structure confirms the general document-count-versus-UID-group-count risk, but it does not establish how many of the reported `author_usi` values repeat or quantify each discrepancy in that collection.

Do not enable `group.facet` for the current UID grouping without validating the deployed Solr version and schema. The Apache Solr grouping reference requires `group.field` to be a single-valued, indexed, string-based field, whereas the shipped `uid` field is numeric (`IntPointField`). This is a mismatch with the documented grouping field requirement as well as an unverified basis for grouped facets; do not infer compatibility from DocValues alone. Grouped faceting is documented as costly and, for distributed search, accurate only when all documents of each group are co-located on one shard.

A possible longer-term approach is the JSON Facet API: bucket by each configured facet field and calculate a `unique(uid)` statistic per bucket. This can express the intended distinct-UID count without changing existing facet fields or the UID schema. The UI would need to display that statistic instead of each bucket's ordinary document `count`, while retaining the same search and filter domain. However, the current Solr reference states that `unique(field)` is not exact once a bucket has more than 100 distinct values. It is therefore not a general exact-count replacement unless approximate counts are acceptable; the reported example's counts are below that threshold, but the live response still needs validation. Confirm behavior for the deployed Solr version and numeric DocValues field type, multi-valued facet semantics, distributed searches, and actual indexed collection before implementation. Per-bucket unique counting can require more CPU and memory than simple document counts, especially for high-cardinality facets; benchmark it on representative data.

If exact grouped counts are required, one schema-level option to evaluate is a single-valued string/DocValues representation of UID used as the grouping field with grouped faceting. This would require schema/index migration and a reindex, and still needs distributed co-location and performance validation. No such schema or facet-method change is made here.

Before adopting either option, compare for every configured facet term (1) normal Solr document count, (2) distinct matching UID count, and (3) the number of UID groups returned after selecting that term. Include documents with multiple facet values, repeated values within a UID, and distributed/sharded indexing in the validation.

## Template Implementation

The template automatically handles grouped results when `groupingActive = 1`:

```html
<f:if condition="{groupingActive}">
    <f:for each="{groupedResults.valueGroups}" as="group" iteration="groupIterator">
        <li>
            <!-- First document in group (always shown) -->
            <f:render partial="Display/Result" arguments="{document: group.primaryDocument, config: config}"/>
            
            <!-- Expand/collapse button -->
            <button
                type="button"
                class="tx-dlf-morevolumes"
                title="{f:translate(key: 'find.list.more', extensionName: 'slub_digitalcollections')}"
                aria-expanded="false"
                aria-controls="volume-list-{config.uid}-{groupIterator.cycle}">
                {f:translate(key: 'find.list.more', extensionName: 'slub_digitalcollections')}
            </button>
            
            <!-- Additional group documents (hidden by default) -->
            <ol class="tx-dlf-volume" id="volume-list-{config.uid}-{groupIterator.cycle}" aria-hidden="true">
                <f:for each="{group.documents}" as="document">
                    <li>
                        <f:render partial="Display/Result" arguments="{document: document, config: config}"/>
                    </li>
                </f:for>
            </ol>
        </li>
    </f:for>
</f:if>
```

### Template Variables

| Variable | Type | Description |
|----------|------|-------------|
| `{groupingActive}` | boolean | True if grouping is enabled |
| `{groupedResults.valueGroups}` | array | Array of grouped results |
| `{group.value}` | string | Group identifier/name |
| `{group.numFound}` | integer | Total results in this group |
| `{group.documents}` | array | Documents in current group |
| `{groupIterator.cycle}` | string | Unique group identifier |

## URL Parameters

Override TypoScript settings via URL parameters:

```
# Single field grouping
?tx_find_find[groupField]=author

# Multiple fields
?tx_find_find[groupFields][0]=collection
&tx_find_find[groupFields][1]=author

# Query grouping
?tx_find_find[groupQuery][0]=year:[1900 TO 1950]

# Parameters
?tx_find_find[groupLimit]=20
?tx_find_find[groupOffset]=0
?tx_find_find[groupSort]=date desc
```

## Practical Examples

### Example 1: Group by Collection

```typoscript
plugin.tx_find.settings.grouping {
    enabled = 1
    field = collection_id
    limit = 10
    sort = title asc
}
```

**Result:** Search results are grouped by collection. Each group shows the first 10 documents sorted by title, with remaining documents collapsible under "more".

### Example 2: Group by Author with Limit

```typoscript
plugin.tx_find.settings.grouping {
    enabled = 1
    field = author
    limit = 5
    sort = date_indexed desc
    numberOfGroups = 1
}
```

**Result:** Results grouped by author, showing newest 5 documents per author first.

### Example 3: Group by Time Periods

```typoscript
plugin.tx_find.settings.grouping {
    enabled = 1
    queries {
        0.query = year:[1800 TO 1850]
        1.query = year:[1851 TO 1900]
        2.query = year:[1901 TO 1950]
        3.query = year:[1951 TO *]
    }
    limit = 15
}
```

**Result:** Results organized into historical periods, showing up to 15 documents per period.

### Example 4: Hierarchical Grouping

```typoscript
plugin.tx_find.settings.grouping {
    enabled = 1
    fields {
        0 = institution
        1 = collection_type
    }
    limit = 20
    numberOfGroups = 1
    truncate = 0
}
```

**Result:** Results grouped first by institution, then by collection type within each institution.

## Disabling Grouping

To disable grouping in specific contexts:

```typoscript
plugin.tx_find.settings.grouping.enabled = 0
```

Or disable via URL:
```
?tx_find_find[grouping][enabled]=0
```

## Performance Considerations

1. **Limit per Group** - Set appropriate `limit` to balance completeness and performance
2. **numberOfGroups** - Set to `0` if the total group count is not needed
3. **truncate** - Enable only when facet counts based on leading group documents are intended
4. **Indexed Fields** - Ensure grouping fields are indexed in Solr
5. **Grouped Facets** - Enable `facets = 1` only after checking Solr field compatibility and measuring the performance cost

## Troubleshooting

### Results Not Grouped

- Verify `grouping.enabled = 1` in TypoScript
- Check that field exists in Solr index: `?debug=true` in Solr query
- Clear TYPO3 cache
- Verify field name matches exactly

### Incomplete Results

- Increase `limit` parameter
- Reduce number of grouping fields
- Check Solr query limitations

### Performance Issues

- Lower `limit` value
- Set `numberOfGroups = 0` if not needed
- Use `truncate = 1` only if facets should reflect leading documents rather than all matching documents
- Use single field grouping instead of multiple fields

## References

- [TYPO3 Find Documentation](https://github.com/subugoe/find)
- [Apache Solr Result Grouping](https://solr.apache.org/guide/solr/latest/query-guide/result-grouping.html)
- [Apache Solr JSON Facet API](https://solr.apache.org/guide/solr/latest/query-guide/json-facet-api.html)
- [Solarium PHP Client](https://solarium.readthedocs.io/)

## Support

- SLUB Dresden: typo3@slub-dresden.de
- GitHub Issues: https://github.com/slub/slub_digitalcollections/issues
