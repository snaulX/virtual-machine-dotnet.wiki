### Hello World
**For work this code who need download framework System from https://github.com/world-of-legends/frameworks-wolvm-dotnet/releases**
```
_loads {
    wolSystem
}
main {
    print : <Hello World:string>;
}
end
```
Hello World with variables:
```
_loads {
    wolSystem
}
stack {
    var {
        a = string PUBLIC set (_a: string) [
			set : &@a , @_a ;
		]
		PUBLIC get [
			return @a ;
		],
        b = string PUBLIC set (_b: string) [
			set : &@b , @_b ;
		]
		PUBLIC get [
			return @b ;
		] 
main {
    @a.#set : <Hello :string>;
    @b.#set : <World:string>;
    print : @a, @b;
}
end
```