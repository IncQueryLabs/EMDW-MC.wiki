# Supported locations for action code

Type  | Case  | Supported
----- | ----- | ---------
OpaqueBehavior  | Operation :arrow_right: Method  | :white_check_mark:
OpaqueBehavior  | State :arrow_right: Entry  | :grey_question:
OpaqueBehavior  | State :arrow_right: Exit  | :grey_question:
OpaqueBehavior  | State :arrow_right: Do activity  | :question: (Not sure that it is supported)
OpaqueBehavior  | Transition :arrow_right: Effect  | :grey_question: 
OpaqueExpression  | Transition :arrow_right: Guard :arrow_right: Specification  | :grey_question:

## Example models
 * [Handwritten complex model in cpp transformation test](https://github.com/IncQueryLabs/EMDW-MC/tree/master/tests/com.incquerylabs.emdw.cpp.transformation.test/model/HandwrittenComplexModel)