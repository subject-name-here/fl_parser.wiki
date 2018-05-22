```
f1(x, y) begin
 return (x + y);
end;

f2(x) begin
 y := x * x;
 y2 := x * x * x - 2 * x + 45;
 return (y >= y2);
end;

begin 
 read(x);
 write( f1(x, 42) );
 write( f1(42, x + 5) + 25 );
 y := f2(f2(f2(f2(x + f1(x, x)))));
 return y;
end
```