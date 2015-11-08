Using `#define` you can create macro commands or simple flags (for use in combination with other preprocessor commands) a macro can be used anywhere inside of your OOS code and will be translated into whatever you have set

##### Examples:

```
//Macros
#define merge(LARG, RARG) LARG##SomethingInTheMiddle##RARG
//LARG => foo; RARG => bar; ==> fooSomethingInTheMiddlebar

#define doSomething(ARG) SQF (SQF player) setVariable ("foobar", ARG)
//ARG => "someVar"; ==> SQF (SQF player) setVariable ("foobar", "someVar")

#define PLAYER SQF player
//==> SQF player

//simple flags
#define foobar
#define someflag
#define _FOOOOOOOOOOOOOOBAAAAAAAR`
```