```
plus_4(x) begin
return (x + 4);
end;

begin
read(y);
z := y * 2 + y % (7 - 1);
z := (y) + plus_4(z) / 2.0;
flag := y == 45 || plus_4(z) == 45 && y != 0;
end
```