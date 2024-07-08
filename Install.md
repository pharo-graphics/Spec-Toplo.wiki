To load this project, evaluate the following script on [Pharo 11, 12 or 13](https://pharo.org/download):

```smalltalk
Metacello new
	baseline: 'SpecToplo';
	repository: 'github://pharo-graphics/Spec-Toplo:master/src';
	load
```

Add this project to your Baseline with:

```Smalltalk
spec baseline: 'SpecToplo' with: [ spec repository: 'github://pharo-graphics/SpecToplo:v0.1.0/src' ].
```