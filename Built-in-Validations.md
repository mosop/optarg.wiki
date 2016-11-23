[WIP]

## Inclusion

```crystal
class SomewhereWarm
  arg "where", any_of: %w(tahiti okinawa hawaii)
end

Trip.parse(%w(gotland)) # => raises an error
```