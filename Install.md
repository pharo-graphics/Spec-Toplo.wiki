To load this project, evaluate the following script on [Pharo 11, 12 or 13](https://pharo.org/download):

```smalltalk
Metacello new
	baseline: 'SpecToplo';
	repository: 'github://pharo-graphics/Spec-Toplo:master/src';
	load
```

Add this project to your Baseline with:

```smalltalk
spec baseline: 'SpecToplo' with: [ spec repository: 'github://pharo-graphics/SpecToplo:v0.2.0/src' ].
```

For development, this script may be convenient:
```smalltalk
{
	'alexandrie'.
	'bloc'.
	'album'.
	'toplo'.
	'spec-toplo'.
} do: [ :repoName |
	IceRepository registry
		select: [ :each | each name asLowercase = repoName ]
		thenDo: [ :each | (each branchNamed: 'dev') checkout. each fetch; pull ] ]
displayingProgress: [ :each | each ].

"Lock Toplo:dev, which transitively locks Album, Bloc, etc."
Metacello new
	baseline: 'Toplo';
	repository: 'github://pharo-graphics/Toplo:dev/src';
	lock.

"Load Spec-Toplo:dev"
Metacello new
	baseline: 'SpecToplo';
	repository: 'github://pharo-graphics/Spec-Toplo:dev/src';
	load.
```