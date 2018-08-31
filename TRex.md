# T-Rex

## Kifejezések


## Egy soros parancsok

### if else
- `@if exp`
- `@else-if`
- `@if-not-null exp`
- `@else-if-not-null`
- `@if-not-empty exp`
- `@else-if-not-empty exp`
- `@else`
- `@end`

```
@if user.boss.available
  A főnök elérhető
@else-if ($this->user->boss->boss->available)
  A fő-főnök elérhető
@else
  Senki sem elérhető
@end
```