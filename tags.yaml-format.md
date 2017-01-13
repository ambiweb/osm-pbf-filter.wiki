# `tags.yaml` format

## Key: Value

`osm-pbf-filter` will match entries if tag equals value. For example, the following configuration will match all members with tag `amenity` equal to `cafe`:

```yaml
amenity: cafe
```

## Key: List of Values

`osm-pbf-filter` will match entries if tag equals one of the values. For example, the following configuration will match all members with tag `place` equal to either `continent`, or `country`, or `city`:

```yaml
place:
  - continent
  - country
  - city
```

## Key: Boolean

`osm-pbf-filter` will match entries if tag exists. For example, the following configuration will match all entries tagged with `boundary`:

```yaml
boundary: yes
```

# Sample `tags.yaml` file

```yaml
place:
  - continent
  - country
  - city
boundary: yes
admin_level: yes
amenity:
  - cafe
  - bar
  - pub
```