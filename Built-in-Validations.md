[WIP]

## Inclusion

```crystal
class Trip
  arg "somewhere_warm", any_of: %w(tahiti okinawa hawaii)
end

Trip.parse(%w(gotland)) # => raises an error
```