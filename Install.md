To load this project, evaluate the following script on [Pharo 14 or 15](https://pharo.org/download):

```smalltalk
Metacello new
	baseline: 'SpecToplo';
	repository: 'github://pharo-graphics/Spec-Toplo:master/src';
	load
```

Add this project to your Baseline with:

```smalltalk
spec baseline: 'SpecToplo' with: [ spec repository: 'github://pharo-graphics/Spec-Toplo:v0.11.0/src' ].
```

For development, this script may be convenient to be executed after load:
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
displayingProgress: [ :each | each ]
```