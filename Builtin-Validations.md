## Inclusion

```crystal
class Trip < Optarg::Model
  arg "somewhere_warm", any_of: %w(tahiti okinawa hawaii)
end

Trip.parse(%w(gotland)) # => raises an error
```

## Minimum Length of Array

[WIP]

## Required

[WIP]