To load this project, evaluate the following script on [Pharo 12, 13 or 14](https://pharo.org/download):

```smalltalk
Metacello new
	baseline: 'SpecToplo';
	repository: 'github://pharo-graphics/Spec-Toplo:master/src';
	load
```

Add this project to your Baseline with:

```smalltalk
spec baseline: 'SpecToplo' with: [ spec repository: 'github://pharo-graphics/Spec-Toplo:v0.6.0/src' ].
```

For development, this script may be convenient to be executed after loading https://github.com/pharo-graphics/BlocBenchs:
```smalltalk
{
	'alexandrie'.
	'bloc'.
	'album'.
	'toplo'.
} do: [ :repoName |
	IceRepository registry
		select: [ :each | each name asLowercase = repoName ]
		thenDo: [ :each | (each branchNamed: 'dev') checkout. each fetch; pull ] ]
displayingProgress: [ :each | each ].

"Lock dev branches"
#(Toplo Album Bloc Alexandrie) do: [ :each |
	Metacello new
		baseline: each;
		repository: ('github://pharo-graphics/{1}:dev/src' format: { each });
		lock ].

"Load Spec-Toplo:dev"
Metacello new
	baseline: 'SpecToplo';
	repository: 'github://pharo-graphics/Spec-Toplo:dev/src';
	load.
```