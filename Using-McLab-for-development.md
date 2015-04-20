Mclab is developed to provide infrastructure to develop various compiler tools for MATLAB. All the tools developed in the Sable lab for MATLAB reuse parts of McLab. Examples of the tools that can be developed using Mclab include static backends for languages such as Fortran, a MATLAB interpreter using the McLab lexer and parser and implementing Aspect oriented programming for MATLAB. The recommended method of using McLab is to compile the project into a jar file and add the jar to the classpath of the project using McLab. The following sections will explain how McLab can be used for tool development. 
###Implementing a static backend
McLab provides various analyses and transformations designed to make the job of writing a static backend for Matlab easier. Three backends have already been implemented by students at the Sable lab and are listed below. 
* [Mc2For](https://github.com/Sable/Mc2For) : A Fortran backend. 
* [MiX10](https://github.com/Sable/MiX10) :  A backend for IBM's X10 language. 
* [VrirGenerator](https://github.com/Sable/VRIRGenerator): A backend for VRIR, a language agnostic IR for array based languages developed as part of the Velociraptor toolkit at the Sable lab. 

Depending on the target language, a variety of information about the program maybe required, such as the type and dimensions(or shape) for the variables in the program. McLab implements analyses, namely [Value analysis](http://www.sable.mcgill.ca/publications/thesis/masters-adubra/tamerthesis.pdf) and [Shape analysis](http://www.sable.mcgill.ca/publications/thesis/master-xli141/sable-thesis-2014-master-xuli.pdf) to collect information about the type and shape respectively. Additionally, McLab also implements analyses to determine whether a variable is complex, [ranges of variable values](http://www.sable.mcgill.ca/publications/thesis/master-xli141/sable-thesis-2014-master-xuli.pdf) and [which variables are integers](http://www.sable.mcgill.ca/publications/thesis/masters-vkumar/thesis.pdf). These analyses are all implemented using the [Tamer](http://www.sable.mcgill.ca/publications/papers/2012-1/oopsla12-dubrau.pdf) analysis framework provided by McLab. Additional analyses can be implemented using Tamer. 

The existing backend implementations also use analyses implemented using the [McSAF](http://www.sable.mcgill.ca/publications/thesis/masters-jdoherty/mcsafthesis.pdf) framework.These analyses are used by default by Tamer. 
#### Generating a CallGraph using Tamer and performing analysis. 
The Tamer analyses mentioned above are all part of the BasicTamerTool. This section describes how the BasicTamerTool can be used to generate a callgraph of the MATLAB program and perform the analyses. In order to generate the callgraph, the tool requires two input parameters : 
 * The types, shape and complexity(whether the variable is complex or real) of the input parameters of the entry point function passed as a String array.  
* A FileEnviroment object of the entry point function. 

The FileEnvironment object is in turn created using a GenericFile object which takes the input file of the entry point function. Following is an example of the same. 
``` Java
String fileIn = fileDir + "/" + fileName;
File file = new File(fileIn);
GenericFile gFile = GenericFile.create(file.getAbsolutePath());
FileEnvironment env = new FileEnvironment(gFile);
```
Next the callgraph needs to be generated and the analysis need to be performed.  
``` Java
ValueAnalysis<AggrValue<BasicMatrixValue>> analysis = BasicTamerTool
				.analyze(inputArgs, env);
```
The analysis information can be accessed invoking the following method
```Java
analysis.getNodeList().get(index).getAnalysis();
```
The AST node for the function can be accessed using the following method. 
```Java
StaticFunction function = analysis.getNodeList.get(i).getAst();
```
