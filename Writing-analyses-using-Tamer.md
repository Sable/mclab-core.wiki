The analysis framework in Tamer uses a visitor pattern similar to the McSAF framework. Additionally, since the TameIR ( the tamer intermediate representation) reuses the expression nodes of the McSAF IR, the analysis framework for Tamer extends the McSAF one. This is done to avoid duplicating functionality. Tamer also has two analysis classes `TIRAbstractSimpleStructuralForwardAnalysis` and `TIRAbstractSimpleStructuralBackwardAnalysis` for forward and backward analyses respectively. Programmers can choose either classes depending on the analysis to be implemented. In this section we will be giving a tutorial on the writing the [reaching definitions](http://en.wikipedia.org/wiki/Reaching_definition) analysis, a forward analysis. Many of the steps will be similar to those in the McSAF analyses. 

We start by extending the `TIRAbstractSimpleStructuralForwardAnalysis` class. 
```Java
public class ReachingDefinitions extends
		TIRAbstractSimpleStructuralForwardAnalysis<Map<String, Set<TIRNode>>>
```
We then define class variables that we need. Note that the reaching definitions analysis requires the NameCollector analysis and the definitely assigned analysis. The tamer implementation is quite similar to the McSAF version. The two analysis can be found [here](https://github.com/Sable/mclab-core/blob/master/languages/Natlab/src/natlab/tame/tamerplus/analysis/DefinedVariablesNameCollector.java) and [here](https://github.com/Sable/mclab-core/blob/master/languages/Natlab/src/natlab/tame/tamerplus/analysis/DefiniteAssignment.java)
```Java
public static boolean DEBUG = false;
	private DefinedVariablesNameCollector fVariableNameCollector;
	private DefiniteAssignment fDefiniteAssignment;
	private Map<String, Set<TIRNode>> fStartMap;
	private LinkedList<TIRNode> fVisitedStmts;
```
