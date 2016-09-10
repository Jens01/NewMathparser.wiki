How to use :
```delphi
var
 MP : TMathParser;
 Error: TError;
begin
    MP := TMathParser.Create;
    try
      MP.Expression := '((4+5)6)7 + Min(3, 4, 5)';
      Error         := MP.GetLastError;
      if Error.IsNoError then
        write(MP.ParserResult.ToString)
      else
        write(Error.ToString);
    finally
      MP.Free;
    end;
    Readln;
end;
```
How to use variables:
```delphi
var
 MP : TMathParser;
 Error: TError;
begin
    MP := TMathParser.Create;
    try
      MP.Expression     := 'a + b';
      MP.Variables['A'] := 5;
      MP.Variables['b'] := 3;
      Error             := MP.GetLastError;
      if Error.IsNoError then
        Writeln(MP.ParserResult.ToString)
      else
        Writeln(Error.ToString);

      // change variable :
      MP.Variables['A'] := 7;
      Writeln(MP.ParserResult.ToString);
    finally
      MP.Free;
    end;
    Readln;
end;
```
How to use dynamic variables:
```delphi
var
 MP : TMathParser;
 Error: TError;
begin
    MP := TMathParser.Create;
    try
      MP.Expression := 'a + b';

      MP.Variables['A'] := function: Double
        begin
          Result := 3 + 3
        end;

      MP.Variables['b'] := function: Double
        begin
          Result := 4
        end;

      Error := MP.GetLastError;
      if Error.IsNoError then
        Writeln(MP.ParserResult.ToString)
      else
        Writeln(Error.ToString);
    finally
      MP.Free;
    end;
    Readln;
end;
```