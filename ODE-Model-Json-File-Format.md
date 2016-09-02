This page contains description of the JSON file format used by the BioDivine tool to represent models based on ordinary differential equations (ODE).

Please note that this specification is not yet stabilised and can change at any moment!

    Model {
    	name: String,
    	variables: [Variable],
    	parameters: [Parameter]
    }

    Variable {
    	name: String,
    	range: Range,
    	thresholds: [Double],
    	?varPoints: {
    		pointCount: Int,
    		segmentCount: Int
    	},
    	equation: [Summand]
    }

    Parameter {
    	name: String,
    	range: Range    	
    }

    Range {
    	min: Double,
    	max: Double
    }

    Summand {
    	constant: Double,
    	?variableIndices: [Int],	//Each element must be a valid index into Model#variables
    	?parameterIndices: [Int],	//Each element must be a valid index into Model#parameters
    	?evaluables: [Evaluable]
    }

    //Evaluable represents a structure that takes some input value(s) (usually a variable)
    //and transforms it in some way. However, this format does not impose any restrictions in this manner.
    //Each Evaluable has to have a type field to distinguish between different variants.
    //Currently several Evaluables are supported:

    Hill : Evaluable {
    	type: "hill",
    	variableIndex: Int, 		//A valid index into Model#variables
    	theta: Double,
    	n: Double, 
    	a: Double,
    	b: Double
    }

    Sigmoid : Evaluable {
    	type: "sigmoid",
    	variableIndex: Int, 		//A valid index into Model#variables
    	theta: Double,
    	k: Double,
    	a: Double,
    	b: Double
    }

    Step : Evaluable {
    	type: "step",
    	variableIndex: Int, 		//A valid index into Model#variables
    	theta: Double,
    	a: Double,
    	b: Double
    }

    Ramp : Evaluable {
		type: "ramp",
    	variableIndex: Int, 		//A valid index into Model#variables
    	lowThreshold: Dobule,
    	highThreshold: Double,
    	a: Double,
    	b: Double
    }

    RampApproximation : Evaluable {
    	type: "ramp_approximation",
    	variableIndex: Int,		//A valid index into Model#variables
    	approximation: [{
    		threshold: Double,
    		value: Double
    	}]
    }

Example:

	{
		name: "Example model",
		variables: [
			{ name: "v1", range: { min: 0.0, max: 1.0 }, thresholds: [0.1, 0.3, 0.6], equation: [
				{ constant: 2.0, variableIndices: [1] }
			]},
			{ name: "v2", range: { min: 0.6, max: 0.7 }, thresholds: [0.66, 0.67, 0.68, 0.69], equation: [
				{ constant: 1.0, variableIndices: [1], parameterIndices: [0], evaluables: [
					{ type: "hill", variableIndex: [0], theta: 1.0, n: 2.0, a: 0.67, b: 0.69 },
					{ type: "sigmoid", variableIndex: [0], theta: 5.0, k: 1.2, a: 0.61, b: 0.65 }
				]}
			]}
		],
		parameters: [
			{ name: "p1", range: { min: 0.05, max: 0.45}}
		]
	}