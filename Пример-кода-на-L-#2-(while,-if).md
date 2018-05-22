```
begin
 x:= 1;
 while (x  >  5) do
 begin 
  x := x + 1;
  if ( x % 2 == 0 ) then  
  begin
   write (x); 
  end
  else begin end; 
 end;

 err := false;
 if (x != 5) 
 then begin err := true; return(1) ; end
 else begin end;

end
```