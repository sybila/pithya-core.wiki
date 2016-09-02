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
    	variableIndices: [Int],		//Each element must be a valid index into Model#variables
    	parameterIndices: [Int],	//Each element must be a valid index into Model#parameters
    	evaluable: [Evaluable]
    }

    //Evaluable represents a structure that takes some input value(s) (usually a variable)
    //and transforms it in some way. However, this format does not impose any restrictions in this manner.
    //Each Evaluable has to have a type field to distignuish between different variants.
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
