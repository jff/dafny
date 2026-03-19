# General Index

## Scripts/

- `bisect-dafny.sh` - Convenience script to bisect commits that affect verification of a Dafny file [CLI]
- `bump_version_number.js` - Automates updating Dafny version numbers across repo artifacts [BUILD]
- `code.sh` - Launches VS Code with this repository's language server DLL override [CLI]
- `download_all_releases.py` - Downloads and extracts all released Dafny binaries for the current platform [BUILD]
- `git-cp.sh` - Performs a history-preserving copy of a file within git [CLI]
- `interact.py` - Interactive command-line client for communicating with a running Dafny server [CLI]
- `package.py` - Builds and packages Darwin/Linux/Windows Dafny releases with bundled Z3 [BUILD]
- `prepare_release.py` - Helper to prepare and create Dafny release branches, tags and notes [BUILD]
- `quicktest.sh` - Small quick verification and backend smoke-test suite. Key: `quicktest`, `a.dfy/b.dfy/c.dfy` [TEST]
- `review.sh` - Automates PR review using GitHub CLI and an AI tool to produce file-level feedback [CLI]
- `test-dafny.sh` - Runs selected lit-style integration tests under the integration test harness. Key: `test-dafny.sh` [TEST]
- `test-exit.py` - Utility to run a command and assert exit-code semantics for tests. Key: `test-exit` [TEST]
- `test.sh` - Run filtered integration tests with optional build/update behavior [BUILD]
- `use-local-boogie.sh` - Copy locally built Boogie DLLs into Dafny Binaries directory [BUILD]

## Source/DafnyBenchmarkingPlugin/

- `JavaBenchmarkCompilationInstrumenter.cs` - Injects JMH annotations into Java output for benchmark-marked classes/methods. Key: `JavaBenchmarkCompilationInstrumenter` [SOURCE_CODE]

## Source/DafnyCore/

- `AlphaConvertingSubstituter.cs` - Substituter that alpha-renames bound variables and preserves explicit this. Key: `AlphaConvertingSubstituter` [SOURCE_CODE]
- `DafnyConsolePrinter.cs` - Console reporter for Dafny verification and error messages. Key: `DafnyConsolePrinter`, `DistillVerificationResult`, `ReportBplError` [SOURCE_CODE]
- `DafnyFile.cs` - Representation and handlers for input Dafny files and extensions. Key: `DafnyFile`, `DafnyFile.CreateAndValidate`, `DafnyFile.Canonicalize` [SOURCE_CODE]
- `DafnyMain.cs` - Top-level orchestration for parsing, resolving, and Boogie pipeline. Key: `DafnyMain`, `DafnyMain.Parse`, `DafnyMain.Resolve`, `DafnyMain.BoogieOnce` [SOURCE_CODE]
- `DafnyOptions.cs` - Command-line and configuration options for Dafny. Key: `DafnyOptions`, `Options`, `Parse`, `ComputePlugins`, `DefaultImmutableOptions` [SOURCE_CODE]
- `DooFile.cs` - Model and I/O for .doo library files and manifest validation. Key: `DooFile`, `DooFile.ManifestData`, `DooFile.Validate` [SOURCE_CODE]
- `Feature.cs` - Feature metadata and unsupported-feature exceptions. Key: `FeatureDescriptionAttribute`, `Feature`, `UnsupportedFeatureException`, `RecoverableUnsupportedFeatureException` [SOURCE_CODE]
- `JsonOutputWriter.cs` - Writes diagnostics and other messages as JSON to output. Key: `JsonOutputWriter`, `DiagnosticMessageData` [SOURCE_CODE]
- `ProofDependencyWarnings.cs` - Analyze verification proof dependencies and emit warnings/suggestions. Key: `VerificationTaskResult`, `ProofDependencyWarnings`, `ReportSuspiciousDependencies`, `GetUnusedFunctions`, `ShouldWarnVacuous` [SOURCE_CODE]
- `Snippets.cs` - Produce source-code snippets for diagnostics. Key: `Snippets`, `WriteSourceCodeSnippet`, `GetFileLine` [SOURCE_CODE]

## Source/DafnyCore.Test/

- `ClonerTest.cs` - Unit test verifying that Cloner preserves body-start token and formal token/type-explicitness when cloning methods. Key: `ClonerKeepsBodyStartTok`, `DummyDecl` [TEST]

## Source/DafnyCore/AST/

- `AstVisitor.cs` - Generic AST visitor framework for traversing Dafny AST. Key: `ASTVisitor<VisitorContext>`, `IASTVisitorContext`, `VisitDeclarations` [SOURCE_CODE]
- `Attributes.cs` - AST representation and helpers for attributes and builtin @-attributes. Key: `Attributes`, `BuiltInAtAttributeSyntax`, `Attributes.ExpandAtAttribute` [SOURCE_CODE]
- `Cloner.cs` - Central AST deep-cloner that duplicates Dafny AST nodes while preserving identity where needed. Key: `ICloneable<T>`, `Cloner`, `AddStatementClone`, `CloneDeclaration`, `CloneType` [SOURCE_CODE]
- `ExtremeCloner.cs` - Base cloner for adding k suffix to extreme predicate calls. Key: `ExtremeCloner`, `CloneCallAndAddK(ApplySuffix)`, `CloneCallAndAddK(FunctionCallExpr)`, `CloneEqualityAndAddK` [SOURCE_CODE]
- `ExtremeLemmaBodyCloner.cs` - Cloner that fills implicit k-1 args in extreme-lemma bodies. Key: `ExtremeLemmaBodyCloner`, `CloneExpr`, `CloneRHS` [SOURCE_CODE]
- `IOrigin.cs` - Interface describing source-origin metadata and token ranges. Key: `IOrigin`, `WithRange` [SOURCE_CODE]
- `Include.cs` - AST node representing an include directive and its canonical path. Key: `Include` [SOURCE_CODE]
- `OriginWrapper.cs` - Delegating wrapper base for IOrigin implementations. Key: `OriginWrapper` [SOURCE_CODE]
- `Program.cs` - Root AST node representing a whole Dafny program. Key: `Program`, `Modules`, `GetFirstTokenForUri` [SOURCE_CODE]
- `SourceOrigin.cs` - Representation of source token ranges and origins. Key: `SourceOrigin` [SOURCE_CODE]
- `Substituter.cs` - Performs expression-level substitutions for receiver, variables, and type parameters in the Dafny AST. Key: `Substituter`, `EMPTY`, `Substitute`, `LetExpr` [SOURCE_CODE]
- `SystemModuleManager.cs` - Manages the program-wide system/module-level type declarations and built-in types used by the resolver. Key: `SystemModuleManager`, `SystemModule`, `PreTypeBuiltins`, `MyHash`, `arrayTypeDecls` [SOURCE_CODE]
- `Tokens.cs` - Helpers and wrapper origins for token ranges, filename formatting, and small origin transformations. Key: `TokenExtensions`, `ToDafnyRange`, `MakeAutoGenerated`, `MakeRefined`, `Contains` [SOURCE_CODE]

## Source/DafnyCore/AST/Expressions/

- `AttributedExpression.cs` - AST node representing an expression with attributes and optional label. Key: `AttributedExpression`, `AddCustomizedErrorMessage`, `Attributes` [SOURCE_CODE]
- `ConcreteSyntaxExpression.cs` - AST node wrapper for concrete-syntax expressions resolved to an expression. Key: `ConcreteSyntaxExpression`, `ResolvedExpression`, `PreResolveSubExpressions` [SOURCE_CODE]
- `DefaultValueExpression.cs` - AST wrapper to represent and resolve omitted actual parameters with defaults. Key: `DefaultValueExpression`, `DefaultValueSubstituter`, `DefaultValueExpressionType / DefaultValueExpressionPreType`, `FillIn` [SOURCE_CODE]
- `Expression.cs` - Base AST node for expressions and expression utilities. Key: `Expression`, `CreateAdd`, `Conjuncts`, `Disjuncts` [SOURCE_CODE]
- `LiteralExpr.cs` - AST node types for literal expressions and negation. Key: `LiteralExpr`, `StringLiteralExpr`, `NegationExpression` [SOURCE_CODE]
- `Specification.cs` - Generic AST container for specification clauses and attributes. Key: `Specification<T>`, `Expressions`, `Attributes` [SOURCE_CODE]
- `StmtExpr.cs` - AST node for statement-expression pairs (S;E). Key: `StmtExpr`, `GetStatementConclusion`, `SetIndent` [SOURCE_CODE]

## Source/DafnyCore/AST/Expressions/Applications/

- `ApplySuffix.cs` - AST node representing application suffixes (calls/apply) on expressions. Key: `ApplySuffix`, `Bindings`, `MethodCallInfo`, `MakeRawApplySuffix`, `SetIndent` [SOURCE_CODE]
- `FunctionCallExpr.cs` - AST node representing a function call expression. Key: `FunctionCallExpr`, `TypeArgumentSubstitutionsWithParents`, `Clone` [SOURCE_CODE]
- `MemberSelectExpr.cs` - AST node for selecting a member (field/function) from an object. Key: `MemberSelectExpr`, `TypeArgumentSubstitutionsWithParents`, `TypeArgumentSubstitutionsAtMemberDeclaration`, `Clone`, `MemberSelectCase` [SOURCE_CODE]
- `SeqSelectExpr.cs` - AST node for selecting element or range from a sequence. Key: `SeqSelectExpr`, `SelectOne`, `SubExpressions` [SOURCE_CODE]

## Source/DafnyCore/AST/Expressions/Comprehensions/

- `ComprehensionExpr.cs` - Base AST node for quantified and comprehension expressions. Key: `ComprehensionExpr`, `UncompilableBoundVars`, `SetIndent` [SOURCE_CODE]
- `ExistsExpr.cs` - AST node for existential quantifier expressions. Key: `ExistsExpr`, `LogicalBody`, `AlphaRename` [SOURCE_CODE]
- `QuantifierExpr.cs` - Base class for quantified expressions and split-quantifier support. Key: `QuantifierExpr`, `SplitQuantifier`, `FullName`, `LogicalBody` [SOURCE_CODE]

## Source/DafnyCore/AST/Expressions/Conditional/

- `NestedMatchCaseStmt.cs` - Nested match case that holds statements with attributes and resolution logic. Key: `NestedMatchCaseStmt`, `Resolve` [SOURCE_CODE]
- `NestedMatchStmt.cs` - AST node for nested match statements with resolution/desugaring. Key: `NestedMatchStmt`, `Resolve`, `CheckLinearNestedMatchStmt` [SOURCE_CODE]

## Source/DafnyCore/AST/Expressions/Conditional/Patterns/

- `IdPattern.cs` - AST node for identifier and constructor patterns in match expressions. Key: `IdPattern`, `Resolve`, `CheckLinearVarPattern` [SOURCE_CODE]

## Source/DafnyCore/AST/Expressions/Datatypes/

- `DatatypeUpdateExpr.cs` - Expression node for functional updates on datatypes. Key: `DatatypeUpdateExpr`, `GetReferences` [SOURCE_CODE]
- `DatatypeValue.cs` - AST node for datatype constructor applications. Key: `DatatypeValue`, `Ctor`, `InferredTypeArgs`, `GetReferences` [SOURCE_CODE]

## Source/DafnyCore/AST/Expressions/Heap/

- `FrameExpression.cs` - Represents frame (reads/modifies) expressions in the AST. Key: `FrameExpression`, `OriginalExpression`, `GetReferences` [SOURCE_CODE]

## Source/DafnyCore/AST/Expressions/Variables/

- `BoundVar.cs` - AST nodes for bound and quantified variables. Key: `BoundVar`, `QuantifiedVar`, `ExtractSingleRange` [SOURCE_CODE]
- `CasePattern.cs` - Represents case patterns (bound var or constructor patterns) and assemblies. Key: `CasePattern<VT>`, `AssembleExpr`, `AssembleExprPreType`, `Vars` [SOURCE_CODE]
- `Formal.cs` - Models formal parameters and special implicit formals. Key: `Formal`, `GetLocalField`, `ImplicitFormal`, `ThisSurrogate` [SOURCE_CODE]
- `IVariableContracts.cs` - Code contracts for the IVariable interface. Key: `IVariableContracts` [SOURCE_CODE]
- `IdentifierExpr.cs` - Identifier expression node and implicit identifier variant. Key: `IdentifierExpr`, `ImplicitIdentifierExpr`, `Is`, `GetReferences` [SOURCE_CODE]
- `NonglobalVariable.cs` - Base class for non-global variables with naming and typing helpers. Key: `NonglobalVariable`, `SanitizeName`, `GetOrCreateCompileName`, `CompileNameShadowable` [SOURCE_CODE]

## Source/DafnyCore/AST/Grammar/

- `ParserNonGeneratedPart.cs` - Parser helper predicates and utilities used by the generated parser. Key: `Parser`, `IsGenericInstantiation`, `IsLambda`, `IsPatternDecl` [SOURCE_CODE]
- `TokenNewIndentCollector.cs` - Compute token indentation for Dafny source formatting. Key: `TokenNewIndentCollector`, `SetMethodLikeIndent`, `SetIndentations`, `GetNewTokenVisualIndent` [SOURCE_CODE]

## Source/DafnyCore/AST/Grammar/Printer/

- `Printer.Expression.cs` - Pretty-printer for Dafny expressions and patterns. Key: `Printer.PrintExtendedExpr`, `Printer.PrintExpr`, `ParensNeeded`, `PrintMatchCaseArgument`, `PrintActualArguments` [SOURCE_CODE]
- `Printer.Statement.cs` - Pretty-printer for Dafny statement AST nodes. Key: `ICanPrint`, `Printer.PrintStatement`, `Printer.PrintConcreteUpdateStatement` [SOURCE_CODE]

## Source/DafnyCore/AST/Members/

- `ConstantField.cs` - AST node representing constant fields with reveal & verification hooks. Key: `ConstantField`, `AutoRevealDependencies`, `ShouldVerify` [SOURCE_CODE]
- `Constructor.cs` - AST node for class constructors (divided-body constructor support). Key: `Constructor`, `BodyInit`, `SetBody` [SOURCE_CODE]
- `ExtremeLemma.cs` - AST representation of an extreme lemma (k-based lemma) declaration. Key: `ExtremeLemma`, `TypeOfK`, `PrefixLemma` [SOURCE_CODE]
- `ExtremePredicate.cs` - AST types for extreme predicates and helpers. Key: `ExtremePredicate`, `KType`, `CreatePrefixPredicateCall`, `LeastPredicate` [SOURCE_CODE]
- `Field.cs` - AST node for class/trait fields with formatting and docstring helpers. Key: `Field`, `SetIndent`, `GetTriviaContainingDocstring` [SOURCE_CODE]
- `Function.cs` - AST node and semantic model for Dafny functions (declarations, bodies, resolution and formatting). Key: `Function`, `TailStatus`, `AllCalls`, `ReadsDoubleStar`, `FrameReadsDoubleStar` [SOURCE_CODE]
- `ICodeContext.cs` - Interfaces and wrappers describing code/verification contexts. Key: `ICodeContext`, `CodeContextWrapper`, `ICallable`, `CallableWrapper`, `NoContext` [SOURCE_CODE]
- `MemberDecl.cs` - Base class for AST member declarations (functions, methods, fields). Key: `MemberDecl`, `Overrides`, `RecursiveCallParameters` [SOURCE_CODE]
- `Method.cs` - AST node representing a Dafny method declaration (body, outs, static, and cloning).. Key: `Method` [SOURCE_CODE]
- `MethodOrFunction.cs` - Shared logic for method and function declarations. Key: `MethodOrFunction`, `ResolveMethodOrFunction`, `HasPrecondition` [SOURCE_CODE]
- `SpecialField.cs` - Special field AST nodes and datatype destructors/discriminators. Key: `SpecialField`, `SpecialField.ID`, `DatatypeDiscriminator`, `DatatypeDestructor` [SOURCE_CODE]

## Source/DafnyCore/AST/Modules/

- `AliasModuleDecl.cs` - AST node for module alias/import declarations (module name = path). Key: `AliasModuleDecl`, `Dereference`, `NavigationRange` [SOURCE_CODE]
- `ExportSignature.cs` - Represents an exported identifier signature and its reference. Key: `ExportSignature`, `GetReferences` [SOURCE_CODE]
- `LiteralModuleDecl.cs` - AST node for a literal module declaration and resolution pipeline hooks. Key: `LiteralModuleDecl`, `Resolve`, `AccessibleSignature`, `SetIndent` [SOURCE_CODE]
- `ModuleDecl.cs` - Abstract AST node for top-level module declarations. Key: `ModuleDecl`, `AccessibleSignature`, `GetTriviaContainingDocstring` [SOURCE_CODE]
- `ModuleDefinition.cs` - Represents Dafny modules (AST node) and provides name, resolution, cloning, and codegen-name utilities. Key: `PrefixNameModule`, `ModuleKindEnum`, `ImplementationKind`, `Implements`, `LegacyModuleNames` [SOURCE_CODE]
- `ModuleExportDecl.cs` - AST node for module export declarations and formatting behavior. Key: `ModuleExportDecl`, `SetupDefaultSignature`, `SetIndent` [SOURCE_CODE]
- `ModuleQualifiedId.cs` - AST node for qualified module identifiers with resolution helpers. Key: `ModuleQualifiedId`, `ResolveTarget`, `SetTarget` [SOURCE_CODE]

## Source/DafnyCore/AST/Statements/

- `BlockByProofStmt.cs` - Statement combining a body with a proof block ('by' proof) and its resolution. Key: `BlockByProofStmt`, `ResolveByProof`, `GenResolve` [SOURCE_CODE]
- `BlockStmt.cs` - AST node for a simple block statement containing a body list. Key: `BlockStmt`, `AppendStmt`, `Clone` [SOURCE_CODE]
- `CalcStmt.cs` - AST representation and helpers for 'calc' proof statements. Key: `CalcStmt`, `CalcOp`, `BinaryCalcOp`, `TernaryCalcOp`, `GetInferredDefaultOp` [SOURCE_CODE]
- `DividedBlockStmt.cs` - Block-like AST node split into init and proper parts for two-phase constructors. Key: `DividedBlockStmt`, `BodyInit`, `BodyProper`, `SeparatorTok` [SOURCE_CODE]
- `OpaqueBlock.cs` - Block statement representing opaque implementation with ensures and modifies. Key: `OpaqueBlock`, `GenResolve` [SOURCE_CODE]
- `SkeletonStatement.cs` - Represents skeleton/placeholder statements with optional omitted parts. Key: `SkeletonStatement`, `ConditionOmitted`, `BodyOmitted` [SOURCE_CODE]
- `Statement.cs` - AST base class for statements and ghostness resolution. Key: `Statement`, `ResolveGhostness`, `CreateLocalVariable`, `SubExpressions` [SOURCE_CODE]

## Source/DafnyCore/AST/Statements/Assignment/

- `AssignOrReturnStmt.cs` - AST node and resolver for the ':-' assign-or-return statement. Key: `AssignOrReturnStmt`, `AssignOrReturnStmt.Resolve`, `DesugarElephantStatement` [SOURCE_CODE]
- `AssignStatement.cs` - AST node for ':=' multi-assign and its resolution. Key: `AssignStatement`, `AssignStatement.Resolve`, `AssignStatement.ResolveGhostness` [SOURCE_CODE]
- `AssignSuchThatStmt.cs` - AST node for nondeterministic assign-such-that statements (:|). Key: `AssignSuchThatStmt`, `GenResolve`, `ResolveGhostness` [SOURCE_CODE]
- `AssignmentRhs.cs` - Abstract base for assignment right-hand-side constructs. Key: `AssignmentRhs`, `SubExpressions`, `CanAffectPreviouslyKnownExpressions` [SOURCE_CODE]
- `ConcreteAssignStatement.cs` - Base class for concrete assignment/update statements. Key: `ConcreteAssignStatement`, `Lhss`, `GenResolve`, `SetIndent` [SOURCE_CODE]
- `LocalVariable.cs` - AST node representing a local variable and its helpers. Key: `LocalVariable`, `AssignUniqueName`, `GetOrCreateCompileName`, `GetLocalField` [SOURCE_CODE]
- `SingleAssignStmt.cs` - AST node for single assignments and ghostness resolution. Key: `SingleAssignStmt`, `LhsIsToGhost_Which`, `ResolveGhostness` [SOURCE_CODE]
- `TypeRhs.cs` - RHS variant that represents a type and holds resolved type info. Key: `TypeRhs`, `PreType`, `Type`, `WasResolved` [SOURCE_CODE]
- `VarDeclStmt.cs` - Local variable declaration statement with optional initializer. Key: `VarDeclStmt`, `SetIndent`, `ResolveGhostness` [SOURCE_CODE]

## Source/DafnyCore/AST/Statements/ControlFlow/

- `AlternativeLoopStmt.cs` - Loop construct with guarded alternatives (case-based loop). Key: `AlternativeLoopStmt`, `Alternatives`, `ResolveGhostness`, `SetIndent` [SOURCE_CODE]
- `AlternativeStmt.cs` - If/case-like alternative statement with guarded branches. Key: `AlternativeStmt`, `ResolveAlternatives`, `Resolve`, `ResolveGhostness` [SOURCE_CODE]
- `BreakOrContinueStmt.cs` - AST node for break/continue statements with label resolution. Key: `BreakOrContinueStmt`, `GetReferences`, `ResolveGhostness` [SOURCE_CODE]
- `ForLoopStmt.cs` - AST node for 'for' loops with index, bounds and direction. Key: `ForLoopStmt`, `LoopIndex`, `ResolveGhostness`, `SetIndent` [SOURCE_CODE]
- `ForallStmt.cs` - AST node modeling the forall statement and its resolution logic. Key: `ForallStmt`, `UncompilableBoundVars`, `ResolveGhostness` [SOURCE_CODE]
- `IfStmt.cs` - AST node for if/else control-flow statements. Key: `IfStmt`, `Resolve`, `ResolveGhostness`, `SetIndent` [SOURCE_CODE]
- `LoopStmt.cs` - Abstract loop AST node with invariants, decreases, and modifies. Key: `LoopStmt`, `LoopSpecificationExpressions`, `InferredDecreases` [SOURCE_CODE]
- `OneBodyLoopStmt.cs` - Loop node variant with a single (optional) body and surrogate computation. Key: `OneBodyLoopStmt`, `ComputeBodySurrogate`, `BodySurrogate` [SOURCE_CODE]
- `WhileStmt.cs` - AST node for while loops with guards and invariants. Key: `WhileStmt`, `Guard`, `LoopBodySurrogate`, `ResolveGhostness` [SOURCE_CODE]

## Source/DafnyCore/AST/Statements/Methods/

- `CallStmt.cs` - Resolved AST node representing procedure/method call statements. Key: `CallStmt`, `ResolveGhostness`, `Bindings` [SOURCE_CODE]
- `PrintStmt.cs` - AST node for print statements and option to enforce print effects. Key: `PrintStmt`, `TrackPrintEffectsOption`, `ResolveGhostness`, `SetIndent` [SOURCE_CODE]
- `ProduceStmt.cs` - AST node base for produce statements (return/yield) with RHS and hidden update. Key: `ProduceStmt` [SOURCE_CODE]

## Source/DafnyCore/AST/Statements/Verification/

- `AssertStmt.cs` - AST node for Dafny assert statements with resolution logic. Key: `AssertStmt`, `CreateErrorAssert`, `HasAssertOnlyAttribute` [SOURCE_CODE]
- `HideRevealStmt.cs` - AST node for hide/reveal statements affecting opacity of definitions. Key: `HideRevealStmt`, `GenResolve`, `ResolveGhostness` [SOURCE_CODE]

## Source/DafnyCore/AST/SyntaxDeserializer/

- `HandWritten.cs` - Deserializer that reads serialized Dafny AST from a decoder. Key: `SyntaxDeserializer`, `ReadFileStart`, `ReadMultiSelectExpr`, `FilesContainer` [SOURCE_CODE]

## Source/DafnyCore/AST/TypeDeclarations/

- `AbstractTypeDecl.cs` - AST node for abstract type declarations and formatting helpers. Key: `AbstractTypeDecl`, `SetIndent`, `GetTriviaContainingDocstring` [SOURCE_CODE]
- `ClassDecl.cs` - AST node for class declarations and related metadata. Key: `ClassDecl`, `HasConstructor`, `NonNullTypeDecl` [SOURCE_CODE]
- `ClassLikeDecl.cs` - Base AST node for class/trait-like declarations. Key: `ClassLikeDecl`, `IsReferenceTypeDecl`, `SetIndent` [SOURCE_CODE]
- `DatatypeCtor.cs` - AST node for datatype constructors. Key: `DatatypeCtor`, `FullName`, `ShouldVerify` [SOURCE_CODE]
- `DatatypeDecl.cs` - Abstract AST node for datatype declarations and formatting helpers. Key: `DatatypeDecl`, `GetGroundingCtor`, `SetIndent`, `AutoRevealDependencies` [SOURCE_CODE]
- `Declaration.cs` - Abstract AST base class for named Dafny declarations with attribute, visibility, and compilation metadata.. Key: `Declaration`, `GetNameRelativeToModule`, `NavigationRange`, `Attributes`, `HasVerifyFalseAttribute` [SOURCE_CODE]
- `IteratorDecl.cs` - AST node representing Dafny iterators and generated iterator members. Key: `IteratorDecl`, `EverIncreasingType`, `CreateIteratorMethodSpecs`, `Resolve` [SOURCE_CODE]
- `NewtypeDecl.cs` - AST representation of Dafny 'newtype' declarations and associated native-type metadata. Key: `NewtypeDecl`, `NativeType`, `RevealableTypeDecl`, `ConcreteBaseType`, `RhsWithArgument` [SOURCE_CODE]
- `NonNullTypeDecl.cs` - Defines non-null wrapper type declarations for class-like types. Key: `NonNullTypeDecl`, `ParentTypes` [SOURCE_CODE]
- `SubsetTypeDecl.cs` - AST node for subset (refined) type declarations and reveal handling. Key: `SubsetTypeDecl`, `AutoRevealDependencies`, `WitnessKind (WKind)` [SOURCE_CODE]
- `TopLevelDecl.cs` - Abstract base for top-level type-like declarations. Key: `TopLevelDecl`, `ParentTypes`, `GetFullCompileName` [SOURCE_CODE]
- `TopLevelDeclWithMembers.cs` - Base class for top-level declarations that contain members and trait handling. Key: `TopLevelDeclWithMembers`, `RegisterMembers`, `InheritanceInformationClass`, `TraitAncestors` [SOURCE_CODE]
- `TraitDecl.cs` - Represents trait declarations and computes downcastability. Key: `TraitDecl`, `SetUpAsReferenceType`, `DowncastableSubTraitsIfMonomorphized`, `CanDowncastIfMonomorphized` [SOURCE_CODE]
- `TypeSynonymDecl.cs` - AST nodes for type synonym declarations and internal synonyms. Key: `TypeSynonymDecl`, `ConcreteTypeSynonymDecl`, `InternalTypeSynonymDecl`, `SynonymInfo` [SOURCE_CODE]
- `TypeSynonymDeclBase.cs` - Base for type synonym/redirecting type declarations and instantiation helpers. Key: `TypeSynonymDeclBase`, `RhsWithArgument`, `RhsWithArgumentIgnoringScope` [SOURCE_CODE]

## Source/DafnyCore/AST/Types/

- `TypeParameter.cs` - AST node representing a type parameter with variance and bounds. Key: `TypeParameter`, `TypeParameter.VarianceSyntax`, `TypeParameter.CloneTypeParameters` [SOURCE_CODE]
- `Types.cs` - Core AST Type hierarchy and normalization/utilities. Key: `Type`, `NormalizeExpand`, `GetAutoInit`, `TypeArgsToString` [SOURCE_CODE]
- `UserDefinedType.cs` - Represents resolved user-defined types and operations on them. Key: `UserDefinedType`, `FromTopLevelDecl`, `UpcastToMemberEnclosingType`, `CreateNonNullType`, `Subst` [SOURCE_CODE]

## Source/DafnyCore/Auditor/

- `Assumption.cs` - Defines assumption descriptions and Assumption record used for audits. Key: `AssumptionDescription`, `Assumption` [SOURCE_CODE]
- `AuditReport.cs` - Aggregates and renders audit assumptions across a Dafny program. Key: `AuditReport`, `BuildReport` [SOURCE_CODE]
- `Auditor.cs` - Rewriter pass that generates audit reports and emits warnings or files. Key: `Auditor`, `ReportFormat`, `GenerateHtmlReport`, `PostResolve` [SOURCE_CODE]

## Source/DafnyCore/Backends/

- `CoverageInstrumenter.cs` - Inserts and manages execution coverage instrumentation in generated code. Key: `CoverageInstrumenter`, `Instrument`, `WriteLegendFile` [SOURCE_CODE]
- `DafnyExecutableBackend.cs` - Abstract executable backend base for Dafny backends. Key: `DafnyExecutableBackend`, `CreateCodeGenerator`, `ImportFilesMapping`, `Compile`, `EmitCallToMain` [SOURCE_CODE]
- `ExecutableBackend.cs` - Abstract base for backends that produce executable target code. Key: `ExecutableBackend`, `ProcessTranslationRecords`, `RunTargetDafnyProgram` [SOURCE_CODE]

## Source/DafnyCore/Backends/CSharp/

- `CsharpCodeGenerator.cs` - C# backend code generator that emits C# source from Dafny AST and runtime helpers.. Key: `CsharpCodeGenerator`, `CreateClass`, `protectedTypeName`, `EmitTypeDescriptorsForClass`, `EmitTypeDescriptorMethod` [SOURCE_CODE]

## Source/DafnyCore/Backends/Cplusplus/

- `CppCodeGenerator.cs` - Generates C++ source and headers from Dafny AST. Key: `CppCodeGenerator`, `UnsupportedFeatures`, `EmitHeader`, `DeclareDatatype`, `CreateClass` [SOURCE_CODE]

## Source/DafnyCore/Backends/Dafny/

- `ASTBuilder.cs` - Builder helpers that assemble DAST modules/classes/methods for Dafny backend. Key: `ProgramBuilder`, `ModuleBuilder`, `ClassBuilder`, `MethodBuilder`, `ModuleContainer` [SOURCE_CODE]
- `BuilderSyntaxTree.cs` - Wrapper syntax-tree node that exposes a backend builder for codegen forks. Key: `BuilderSyntaxTree<T>`, `Fork` [SOURCE_CODE]
- `DafnyCodeGenerator.cs` - Rust-targeted single-pass Dafny backend that builds an intermediate DAST/RAST program representation. Key: `DafnyCodeGenerator`, `Start`, `Build`, `GetCompileNameNotProtected`, `EmitCoercionIfNecessary` [SOURCE_CODE]

## Source/DafnyCore/Backends/GoLang/

- `GoCodeGenerator.cs` - Go backend code generator for Dafny programs (emits Go sources and module/import wiring).. Key: `GoCodeGenerator`, `EmitHeader`, `EmitCallToMain`, `CreateClass`, `CreateModule` [SOURCE_CODE]

## Source/DafnyCore/Backends/Java/

- `JavaCodeGenerator.cs` - Java backend code generator for Dafny: emits Java source for Dafny programs.. Key: `JavaCodeGenerator`, `ClassWriter`, `EmitCallToMain`, `EmitHeader`, `DeclareSpecificOutCollector` [SOURCE_CODE]

## Source/DafnyCore/Backends/JavaScript/

- `JavaScriptCodeGenerator.cs` - JavaScript backend: emit JavaScript code for Dafny programs. Key: `JavaScriptCodeGenerator`, `EmitHeader`, `CreateClass`, `CreateIterator`, `DeclareDatatype` [SOURCE_CODE]

## Source/DafnyCore/Backends/Library/

- `LibraryBackend.cs` - Backend that packages a Dafny program into a .doo library archive. Key: `LibraryBackend`, `Compile`, `CompileTargetProgram` [SOURCE_CODE]

## Source/DafnyCore/Backends/Python/

- `PythonCodeGenerator.cs` - Python backend code generator for Dafny programs (emits Python modules, classes, and import wiring).. Key: `PythonCodeGenerator`, `EmitHeader`, `EmitCallToMain`, `CreateModule`, `DependOnModule` [SOURCE_CODE]

## Source/DafnyCore/Backends/Rust/

- `RustBackend.cs` - Backend to emit, compile, and run Rust code generated from Dafny. Key: `RustBackend`, `ImportFilesMapping`, `WriteCargoFile`, `ImportRuntimeTo` [SOURCE_CODE]
- `RustCodeGenerator.cs` - Rust backend driver that compiles Dafny DAST into Rust source. Key: `RustCodeGenerator`, `CreateCompiler`, `Compile`, `EmitCallToMain` [SOURCE_CODE]

## Source/DafnyCore/Backends/SinglePassCodeGenerator/

- `SinglePassCodeGenerator.Expression.cs` - Single-pass backend emitter for Dafny expressions to target code. Key: `SinglePassCodeGenerator.EmitExpr`, `EmitDatatypeValue`, `EmitApplyExpr`, `EmitQuantifierExpr`, `CreateIIFE_ExprBody` [SOURCE_CODE]
- `SinglePassCodeGenerator.Statement.cs` - Statement-to-target-language translation logic for the single-pass code generator (statement rewriting).. Key: `SinglePassCodeGenerator`, `TrStmt`, `IsExtractStatement`, `FindExtractStatement`, `enclosingVarDecl` [SOURCE_CODE]
- `SinglePassCodeGenerator.cs` - Abstract base class and utilities for single-pass Dafny backends that emit target-language code. Key: `SinglePassCompilerExtensions`, `CanCompile`, `SinglePassCodeGenerator`, `Plugin`, `UnsupportedFeatures` [SOURCE_CODE]

## Source/DafnyCore/CompileNestedMatch/

- `MatchAst.cs` - AST nodes and contexts for pattern-match expressions and statements. Key: `MatchExpr`, `MatchStmt`, `MatchingContext` [SOURCE_CODE]
- `MatchFlattener.cs` - Rewrites nested pattern-matching into flat matches and if-chains. Key: `MatchFlattener`, `CompilePatternPaths`, `CompileHeadsContainingConstructor`, `CompileHeadsContainingLiteralPattern`, `CreateBoundVariable` [SOURCE_CODE]

## Source/DafnyCore/CounterExampleGeneration/

- `DafnyModel.cs` - Wrapper for Boogie Model to extract Dafny counterexample values. Key: `DafnyModel`, `ExtractModel`, `GetFormattedDafnyType`, `GetExpansion` [SOURCE_CODE]
- `PartialState.cs` - Represents and converts a captured Boogie state into Dafny assumptions. Key: `PartialState`, `ExpandedVariableSet`, `AsAssumption`, `SetupVars / SetupBoundVars` [SOURCE_CODE]

## Source/DafnyCore/GeneratedFromDafny/

- `D2DPrettyPrinter.cs` - Generated stub pretty-printer returning placeholder text [GENERATED]
- `DAST.cs` - Generated C# representation of the DAST (Dafny AST) algebraic types and helpers. Key: `Name`, `Module`, `ModuleItem` [GENERATED]
- `DAST_Format.cs` - Auto-generated C# representation of Dafny formatting types [GENERATED]
- `DCOMP.cs` - Generated DCOMP helper module: transforms DAST into RUST-target RAST modules and emits compiler utilities. Key: `COMP`, `GenModule`, `GenClass` [GENERATED]
- `DafnyCompilerRustUtils.cs` - Generated runtime/support code for a compiled Dafny program (Rust utils) [GENERATED]
- `FactorPathsOptimization.cs` - Generated C# code for FactorPathsOptimization Dafny module [GENERATED]
- `Formatting.cs` - Generated indentation reformatter helper for Dafny tokens [GENERATED]
- `FuncExtensions.cs` - Generated delegate helper extensions for downcasting function delegates [GENERATED]
- `RAST.cs` - Auto-generated Rust AST/runtime helpers emitted from Dafny code [GENERATED]
- `ResolvedDesugaredExecutableDafnyPlugin.cs` - Generated Dafny plugin code (pretty-printer) compiled to C# [GENERATED]
- `Std_Arithmetic_DivInternals.cs` - Generated helpers for integer division internals [GENERATED]
- `Std_Arithmetic_DivInternalsNonlinear.cs` - Generated placeholder namespace for nonlinear division internals [GENERATED]
- `Std_Arithmetic_DivMod.cs` - Generated arithmetic utility asserting a modulus property [GENERATED]
- `Std_Arithmetic_GeneralInternals.cs` - Generated placeholder for general arithmetic internals [GENERATED]
- `Std_Arithmetic_Logarithm.cs` - Generated integer logarithm helper [GENERATED]
- `Std_Arithmetic_ModInternals.cs` - Generated modulus helper with a recursive mod implementation [GENERATED]
- `Std_Arithmetic_ModInternalsNonlinear.cs` - Generated stub for nonlinear mod internals [GENERATED]
- `Std_Arithmetic_Mul.cs` - Generated stub for multiplication internals [GENERATED]
- `Std_Arithmetic_MulInternals.cs` - Generated multiplication helpers for BigInteger [GENERATED]
- `Std_Arithmetic_MulInternalsNonlinear.cs` - Generated placeholder for nonlinear multiplication internals [GENERATED]
- `Std_Arithmetic_Power.cs` - Generated power function for integers [GENERATED]
- `Std_Arithmetic_Power2.cs` - Generated helper to compute powers of two [GENERATED]
- `Std_Collections_Seq.cs` - Auto-generated C# implementation of Dafny sequence utilities [GENERATED]
- `Std_Math.cs` - Generated basic math helpers (min, max, abs) [GENERATED]
- `Std_Strings.cs` - Generated string conversion and escaping helpers [GENERATED]
- `Std_Strings_CharStrEscaping.cs` - Generated routines for escaping and unescaping rune sequences [GENERATED]
- `Std_Strings_DecimalConversion.cs` - Generated decimal conversion utilities for runes and naturals [GENERATED]
- `Std_Strings_HexConversion.cs` - Generated hex conversion utilities for runes and naturals [GENERATED]
- `Std_Wrappers.cs` - Generated standard wrapper types (Option/Result/Outcome) for Dafny runtime [GENERATED]

## Source/DafnyCore/Generic/

- `ConsoleErrorReporter.cs` - Console error reporter that prints diagnostics to output writer. Key: `ConsoleErrorReporter`, `MessageCore` [SOURCE_CODE]
- `EmptyNode.cs` - Empty AST node placeholder with no children. Key: `EmptyNode` [SOURCE_CODE]
- `ErrorRegistry.cs` - Registry for error details and automated code actions. Key: `ErrorRegistry`, `DafnyAction`, `DafnyCodeActionEdit`, `DafnyPosition / DafnyRange` [SOURCE_CODE]
- `ErrorReporter.cs` - Abstract diagnostic reporting API for Dafny components. Key: `ErrorReporter`, `MessageCore`, `FormatDiagnostic` [SOURCE_CODE]
- `Name.cs` - Represents a named identifier with source origin and helpers. Key: `Name`, `Prepend`, `Append`, `Update` [SOURCE_CODE]
- `Node.cs` - Base AST node class with traversal and token ownership utilities. Key: `Node`, `Visit`, `OwnedTokens`, `GetStartTriviaDocstring`, `SyntaxConstructorAttribute` [SOURCE_CODE]
- `NodeExtensions.cs` - Extension helpers for AST node traversal and docstring extraction. Key: `NodeExtensions`, `GetDocstring`, `FindNode / FindNodeChain / FindNodesInUris` [SOURCE_CODE]
- `Reporting.cs` - Diagnostics enums and a no-op error reporter sink. Key: `ErrorLevel`, `MessageSource`, `DafnyRelatedInformation`, `ErrorReporterSink` [SOURCE_CODE]
- `Util.cs` - General-purpose utility helpers used across the compiler. Key: `Util`, `Sets.Empty<T>`, `TokensWithEscapes`, `UnescapedCharacters`, `Comma` [SOURCE_CODE]

## Source/DafnyCore/Grammar/

- `ProgramParser.cs` - Orchestrates parsing of Dafny source files and includes. Key: `ProgramParser`, `ParseFiles`, `ParseFileWithErrorHandling`, `TryParseIncludes` [SOURCE_CODE]

## Source/DafnyCore/Grammar/Printer/

- `Printer.cs` - Pretty-printer and serializer for Dafny AST. Key: `Printer`, `PrintProgram`, `ExprToString`, `PrintTopLevelDecls` [SOURCE_CODE]

## Source/DafnyCore/Options/

- `BoogieOptionBag.cs` - Command-line options and legacy bindings for Boogie and solver settings. Key: `BoogieOptionBag`, `BoogieArguments`, `Cores`, `SolverResourceLimit`, `SplitArguments` [SOURCE_CODE]
- `CommonOptionBag.cs` - Central registry of command-line Option definitions and legacy bindings for Dafny CLI/LSP. Key: `EnsureStaticConstructorHasRun`, `ProgressOption`, `SplitOptionValueIntoFiles`, `TypeSystemRefresh`, `GeneralTraits` [SOURCE_CODE]
- `DafnyCommands.cs` - Predefined groups of CLI options and file arguments used by Dafny subcommands. Key: `FileArgument`, `FilesArgument`, `VerificationOptions`, `TranslationOptions`, `ResolverOptions` [SOURCE_CODE]
- `DafnyProject.cs` - Parses and models Dafny project (.toml) files and file globs. Key: `DafnyProject`, `Open`, `GetRootSourceUris` [SOURCE_CODE]
- `OptionCompatibility.cs` - Checks compatibility of Dafny options between local and library builds. Key: `OptionCompatibility`, `CheckOptionMatches`, `OptionValuesImplied`, `CheckOptionLocalImpliesLibrary` [SOURCE_CODE]
- `TranslationRecord.cs` - Model and validation for Dafny translation-record (.dtr) files. Key: `TranslationRecord`, `ReadValidateAndMerge`, `Validate` [SOURCE_CODE]

## Source/DafnyCore/Pipeline/

- `BoogieExtensions.cs` - Extension methods converting Boogie/Dafny positions to LSP ranges. Key: `BoogieExtensions`, `LineOffset / ColumnOffset`, `ToLspRange`, `GetLspPosition / ToLspPosition` [SOURCE_CODE]
- `Compilation.cs` - Orchestrates a single-program compilation lifecycle: parse, resolve, schedule and run verification tasks, and publish diagnostics/events.. Key: `CreateCompilation`, `FilePosition`, `Compilation`, `DetermineRootFiles`, `ParseAsync` [SOURCE_CODE]
- `ObservableErrorReporter.cs` - Reactive error reporter that publishes diagnostics and maintains counts. Key: `ObservableErrorReporter`, `Updates`, `MessageCore` [SOURCE_CODE]
- `TextDocumentLoader.cs` - Loads and resolves Dafny documents on a large-stack background thread. Key: `TextDocumentLoader`, `ParseAsync`, `ResolveAsync` [SOURCE_CODE]

## Source/DafnyCore/Plugins/

- `IExecutableBackend.cs` - Plugin interface for executable compilation backends. Key: `IExecutableBackend`, `CompileTargetProgram`, `OnPostGenerate`, `OuterModule / TranslationRecords / TranslationRecordOutput` [SOURCE_CODE]

## Source/DafnyCore/Resolver/

- `CallGraphBuilder.cs` - Builds and populates the program call graph during resolution. Key: `CallGraphBuilder`, `CallGraphASTVisitor`, `AddCallGraphEdge`, `AddTypeDependencyEdges` [SOURCE_CODE]
- `ExpressionTester.cs` - Checks whether expressions are compilable (non-spec) and reports errors. Key: `ExpressionTester`, `ExpressionTester.CheckIsCompilable`, `ExpressionTester.IsTypeTestCompilable` [SOURCE_CODE]
- `FuelAdjustment.cs` - Validates and applies fuel attributes for functions and callables. Key: `FuelAdjustment`, `FuelAdjustmentVisitor`, `FuelAdjustmentContext` [SOURCE_CODE]
- `GhostInterestVisitor.cs` - Visitor that determines ghost vs compilable statements and enforces rules. Key: `GhostInterestVisitor`, `Visit`, `Error` [SOURCE_CODE]
- `InferDecreasesClause.cs` - Infer default decreases clauses for callables. Key: `InferDecreasesClause`, `FillInDefaultDecreases`, `FillInDefaultDecreasesClauses`, `FrameToObjectSet` [SOURCE_CODE]
- `ModuleResolver.cs` - Resolves module declarations, exports, visibility, and related type/constraint properties during Dafny name/type resolution. Key: `ModuleResolutionResult`, `ModuleResolver`, `ICanResolveNewAndOld`, `ICanResolve`, `FrameExpressionUse` [SOURCE_CODE]
- `ProgramResolver.cs` - Orchestrates module resolution, dependency graph, and system module handling. Key: `ProgramResolver`, `Resolve`, `ComputeModuleDependencyGraph`, `ResolveSystemModule`, `InstantiateReplaceableModules` [SOURCE_CODE]
- `SubsetConstraintGhostChecker.cs` - Checks subset/non-ghost comprehension bound-var constraints are compilable. Key: `SubsetConstraintGhostChecker`, `FirstErrorCollector` [SOURCE_CODE]
- `TailRecursion.cs` - Analyzes methods/functions for tail-recursiveness. Key: `TailRecursion`, `TailRecursion.DetermineTailRecursion`, `TailRecursion.CheckTailRecursive` [SOURCE_CODE]
- `TypeCharacteristicChecker.cs` - Infer and validate type-parameter characteristics (equality, nonemptiness, auto-init). Key: `TypeCharacteristicChecker`, `InferAndCheck`, `InferRequiredEqualitySupport`, `Check` [SOURCE_CODE]
- `TypeConstraint.cs` - Represents type constraints and deferred type-inference error reporting. Key: `TypeConstraint`, `ErrorMsg / ErrorMsgWithToken / ErrorMsgWithBase`, `ReportErrors` [SOURCE_CODE]

## Source/DafnyCore/Resolver/BoundsDiscovery/

- `BoundsDiscovery.cs` - Discover bounds for quantified and comprehension variables to ensure finiteness and allocation-independence. Key: `BoundsDiscoveryVisitor`, `DiscoverBestBounds_MultipleVars`, `FrameArrowToObjectSet`, `DiscoverAllBounds_Aux_SingleVar` [SOURCE_CODE]

## Source/DafnyCore/Resolver/NameResolutionAndTypeInference/

- `CheckTypeInferenceVisitor.cs` - Visitor that checks types are fully inferred/valid after resolution. Key: `CheckTypeInferenceVisitor`, `IsDetermined`, `CheckTypeIsDetermined` [SOURCE_CODE]
- `NameResolutionAndTypeInference.cs` - Name resolution and type-inference routines used by the Dafny resolver phase. Key: `ModuleResolver`, `ResolveNamesAndInferTypes`, `ResolveExpression`, `SolveAllTypeConstraints`, `AddXConstraint` [SOURCE_CODE]
- `XConstraint.cs` - Represents deferred type constraints used during type inference and resolution. Key: `XConstraint`, `Confirm` [SOURCE_CODE]

## Source/DafnyCore/Resolver/PreType/

- `Flows.cs` - Flow graph primitives to drive pre-type refinement and joins. Key: `Flow`, `FlowIntoVariable`, `FlowBetweenExpressions`, `Join`, `Joins` [SOURCE_CODE]
- `INewOrOldResolver.cs` - Interface describing resolver capabilities used before/while resolving 'new'/'old' contexts. Key: `INewOrOldResolver`, `ResolveExpression`, `ResolveStatement` [SOURCE_CODE]
- `PreType.cs` - Core representation and operations for 'pre-types' used during name resolution. Key: `PreType`, `PreTypeProxy`, `DPreType`, `Normalize` [SOURCE_CODE]
- `PreTypeAdvice.cs` - Default-type 'advice' for assigning fallback pre-types to unresolved proxies. Key: `Advice`, `TypeAdvice`, `CommonAdvice` [SOURCE_CODE]
- `PreTypeConstraints.cs` - Manages and solves pre-type inference constraints. Key: `PreTypeConstraints`, `PartiallySolveTypeConstraints`, `TryResolveTypeProxiesUsingKnownBounds` [SOURCE_CODE]
- `PreTypeResolve.ActualParameters.cs` - Resolves actual argument expressions and enforces parameter binding rules. Key: `ResolveActualParameters`, `GetLocationInformation`, `ActualBindings` [SOURCE_CODE]
- `PreTypeResolve.Expressions.cs` - Expression-side pre-type resolution logic used by the new resolver to create constraints for type inference. Key: `ResolveExpression`, `AddSubtypeConstraint`, `AddConfirmation`, `CreatePreTypeProxy`, `Constraints.AddGuardedConstraint` [SOURCE_CODE]
- `PreTypeResolve.Statements.cs` - Pre-type-resolution logic for Dafny statement nodes, handling scoping, labels, loop context, and statement-specific checks. Key: `PreTypeResolver`, `DominatingStatementLabels`, `EnclosingStatementLabels`, `EnclosingMethodCall`, `EnclosingInputParameterFormals` [SOURCE_CODE]
- `PreTypeResolve.cs` - Pre-type inference and pre-type resolution logic used by the Resolver to map Dafny Types to PreType representations and manage pre-type constraints. Key: `ResolverPass`, `PreTypeResolver`, `PreTypeInferenceModuleState`, `CreatePreTypeProxy`, `Type2PreType` [SOURCE_CODE]
- `PreTypeToType.cs` - Converts inferred pre-types to resolved Dafny Types. Key: `PreTypeToTypeVisitor`, `VisitConstantsAndRedirectingTypes`, `PostVisitOneExpression` [SOURCE_CODE]
- `TypeRefinementVisitor.cs` - Collects and solves type-refinement constraints after pre-type inference. Key: `TypeRefinementVisitor`, `Solve`, `PostVisitOneExpression`, `VisitPattern`, `VisitField` [SOURCE_CODE]
- `UnderspecificationDetector.cs` - Detects underspecified / undetermined pre-types and related issues. Key: `UnderspecificationDetector`, `DetectUnderspecificationVisitor`, `CheckPreTypeIsDetermined`, `ResolveOp` [SOURCE_CODE]

## Source/DafnyCore/Rewriters/

- `AutoContractsRewriter.cs` - Automatically injects dynamic-frame boilerplate into classes with {:autocontracts}. Key: `AutoContractsRewriter`, `ProcessClassPreResolve`, `ProcessClassPostResolve`, `CreateResolvedValidCall` [SOURCE_CODE]
- `AutoGeneratedToken.cs` - Wrapper origin to mark auto-generated AST tokens. Key: `AutoGeneratedOrigin`, `Unwrap`, `WrapExpression` [SOURCE_CODE]
- `AutoReqFunctionRewriter.cs` - Automatically derives requires for nested function calls ( {:autoReq} ). Key: `AutoReqFunctionRewriter`, `PostResolveIntermediate`, `GenerateAutoReqs`, `gatherReqs`, `AutoReqSubstituter` [SOURCE_CODE]
- `AutoRevealFunctionDependencies.cs` - Auto-inserts reveal statements for implicit function dependencies. Key: `AutoRevealFunctionDependencies`, `GetEnumerator`, `ExprToFunctionalDependencies`, `BuildRevealStmt` [SOURCE_CODE]
- `ExpectContracts.cs` - Rewriter that wraps extern declarations with runtime expect checks. Key: `ExpectContracts`, `ExpectContracts.CreateContractExpectStatement`, `CallRedirector` [SOURCE_CODE]
- `ForallStmtRewriter.cs` - Rewriter that computes effective ensures for forall statements. Key: `ForallStmtRewriter`, `ForAllStmtVisitor`, `InvertExpression` [SOURCE_CODE]
- `InductionHeuristic.cs` - Heuristic to decide when to apply induction in proofs. Key: `InductionHeuristic`, `VarOccursInArgumentToRecursiveFunction`, `VarOccursInArgumentToRecursiveFunction` [SOURCE_CODE]
- `InductionRewriter.cs` - Infer and attach induction attributes and triggers. Key: `InductionRewriter`, `ComputeInductionVariables`, `ComputeInductionTriggers`, `InductionVisitor` [SOURCE_CODE]
- `LocalLinter.cs` - Local linter that emits warnings for suspicious 'old' and negated asserts. Key: `LocalLinter`, `UselessOldLinterVisitor` [SOURCE_CODE]
- `OpaqueMemberRewriter.cs` - Hide opaque function bodies and generate reveal lemmas. Key: `OpaqueMemberRewriter`, `GenerateRevealLemma`, `AnnotateRevealFunction` [SOURCE_CODE]
- `PrecedenceLinter.cs` - Linter checking expression precedence and unusual indentation. Key: `PrecedenceLinter`, `PrecedenceLinterVisitor`, `VisitOneExpr` [SOURCE_CODE]
- `RefinementTransformer.cs` - Transforms a Dafny module that refines another by merging, cloning, and checking refinements. Key: `RefinementTransformer`, `PreResolve`, `PreResolveWorker`, `MergeTopLevelDecls`, `CloneFunction` [SOURCE_CODE]
- `RunAllTestsMainMethod.cs` - Adds a synthetic main that runs all {:test} annotated methods. Key: `RunAllTestsMainMethod`, `IncludeTestRunner`, `PostResolve`, `PrintTestFailureStatement` [SOURCE_CODE]

## Source/DafnyCore/Triggers/

- `ComprehensionTriggerGenerator.cs` - Generates and manages triggers for split comprehensions/quantifiers. Key: `ComprehensionTriggerGenerator`, `ComputeTriggers`, `CommitTriggers` [SOURCE_CODE]
- `ExprSubstituter.cs` - Substituter that replaces expressions with identifier placeholders for triggers. Key: `ExprSubstituter`, `TryGetExprSubst`, `Substitute` [SOURCE_CODE]
- `QuantifierSplitter.cs` - Splits quantifiers into simpler conjunctive/disjunctive pieces for trigger stability. Key: `QuantifierSplitter`, `SplitExpr / SplitQuantifier`, `Commit` [SOURCE_CODE]
- `SplitPartTriggerWriter.cs` - Decides triggers for a single split quantifier/comprehension part. Key: `SplitPartTriggerWriter`, `DetectAndFilterLoopingCandidates`, `RewriteMatchingLoop`, `CommitTrigger` [SOURCE_CODE]
- `TriggerExtensions.cs` - Helpers for trigger expression matching, equality and deduplication. Key: `ExprExtensions`, `DeduplicateExtension.Deduplicate`, `ShallowEq_Top`, `MatchesTrigger` [SOURCE_CODE]
- `TriggersCollector.cs` - Collects and annotates trigger candidate terms for quantifiers. Key: `TriggersCollector`, `Annotate`, `CollectTriggers`, `PrepareExprForInclusionInTrigger` [SOURCE_CODE]

## Source/DafnyCore/Verifier/

- `BoogieGenerator.BoogieFactory.cs` - Factory helpers to build Boogie types/expressions and builtin function calls for the Dafny->Boogie encoding. Key: `BuiltinFunction`, `BplBvType`, `BplBvLiteralExpr`, `BplFp32Type`, `BplFp64Type` [SOURCE_CODE]
- `BoogieGenerator.Decreases.cs` - Generates Boogie checks for decreases/termination obligations. Key: `CheckCallTermination`, `DecreasesCheck`, `ComputeLessEq`, `CompatibleDecreasesTypes` [SOURCE_CODE]
- `BoogieGenerator.DefiniteAssignment.cs` - Tracks and emits definite-assignment trackers for variables/fields. Key: `NeedsDefiniteAssignmentTracker`, `AddDefiniteAssignmentTracker`, `MarkDefiniteAssignmentTracker`, `CheckDefiniteAssignment` [SOURCE_CODE]
- `BoogieGenerator.ExpressionTranslator.cs` - Translates Dafny expressions into Boogie expressions, managing heap, frames, layers and fuel settings.. Key: `ExpressionTranslator`, `TrExpr`, `HeapExpr`, `HeapExprForArrow`, `Old` [SOURCE_CODE]
- `BoogieGenerator.ExpressionWellformed.cs` - Generates Boogie code that checks well-formedness of Dafny expressions and emits related assumptions/assertions.. Key: `WFOptions`, `ProcessSavedReadsChecks`, `CheckWellformedAndAssume`, `ReadsCheckDelayer`, `CheckFloatNaN` [SOURCE_CODE]
- `BoogieGenerator.Extremes.cs` - Generates Boogie axioms for Dafny extreme (least/greatest) predicates. Key: `AddPrefixPredicateAxioms`, `PrefixSubstitution` [SOURCE_CODE]
- `BoogieGenerator.Fields.cs` - Boogie emission for Dafny fields and constant-field well-formedness checks. Key: `GetField`, `GetReadonlyField`, `AddWellformednessCheck`, `GetField(MemberSelectExpr)` [SOURCE_CODE]
- `BoogieGenerator.Functions.Wellformedness.cs` - Emits Boogie procedures to check function well-formedness and WF obligations. Key: `FunctionWellformednessChecker`, `Check`, `GetBodyCheckBuilder`, `GetPostCheckBuilder` [SOURCE_CODE]
- `BoogieGenerator.Functions.cs` - Generates Boogie axioms and related declarations for Dafny function definitions and their specs.. Key: `AddFunctionAxiom`, `AddFunctionConsequenceAxiom`, `GetFunctionAxiom` [SOURCE_CODE]
- `BoogieGenerator.Iterators.cs` - Boogie generation for Dafny iterators (specs and implementations). Key: `AddIteratorSpecAndBody`, `AddIteratorProc`, `AddIteratorWellformednessCheck`, `AddIteratorImpl`, `YieldHavoc` [SOURCE_CODE]
- `BoogieGenerator.LetExpr.cs` - Translates Dafny let (including let-such-that) into Boogie. Key: `LetDesugaring`, `TrLetExpr`, `LetSuchThatExprInfo` [SOURCE_CODE]
- `BoogieGenerator.Methods.cs` - Partial BoogieGenerator: translates class members (fields, functions, methods) and emits Boogie axioms/triggers for them. Key: `AddClassMembers`, `AddIsAndIsAllocForReferenceType`, `AddFunction_Top`, `AddMethod_Top`, `AddInstanceFieldAllocationAxioms` [SOURCE_CODE]
- `BoogieGenerator.Reveal.cs` - Boogie translation helpers for hide/reveal statements and related side-effects. Key: `TranslateRevealStmt`, `TrStmtSideEffect` [SOURCE_CODE]
- `BoogieGenerator.SplitExpr.cs` - Expression splitting and inlining logic for verification condition generation. Key: `TrSplitExpr`, `TrSplitFunctionCallExpr`, `InductionCases` [SOURCE_CODE]
- `BoogieGenerator.Types.cs` - Boogie AST emission for Dafny type constructors and arrow (function) types; emits axioms and selector functions.. Key: `BoogieGenerator`, `AddArrowTypeAxioms`, `AddTyAxioms`, `SelectorFunction`, `SelectorSemantics` [SOURCE_CODE]
- `BoogieGenerator.cs` - Core BoogieGenerator: program prelude handling, global translation state and helper utilities for generating Boogie AST. Key: `CanVerifyOrigin`, `BoogieGenerator`, `TranslatorFlags`, `PredefinedDecls`, `AddOtherDefinition` [SOURCE_CODE]
- `BoogieStmtListBuilder.cs` - Builder that collects Boogie statements and tracks assertions. Key: `BoogieStmtListBuilder`, `Add(Cmd)`, `WithContext` [SOURCE_CODE]
- `CaptureStateExtensions.cs` - Utilities to insert capture-state Boogie commands for models and test generation. Key: `CaptureStateExtensions`, `AddCaptureState`, `CaptureState` [SOURCE_CODE]
- `ProofDependency.cs` - Representation of proof dependencies used by the verifier. Key: `ProofDependency`, `ProofObligationDependency`, `RequiresDependency`, `EnsuresDependency`, `CallDependency` [SOURCE_CODE]
- `ProofDependencyManager.cs` - Tracks proof dependency IDs and maps Boogie id attributes to dependency objects. Key: `ProofDependencyManager`, `GetProofDependencyId`, `AddProofDependencyId`, `GetFullIdDependency` [SOURCE_CODE]
- `ProofObligationDescription.cs` - Defines textual and expression-based descriptions for verification proof obligations used by the Dafny verifier.. Key: `ProofObligationDescription`, `ToSubstitutableExpression`, `MakePrimedBoundVars`, `MakePrimedBoundVarSubstMap`, `MakePrimedBoundVarsAndRange` [SOURCE_CODE]

## Source/DafnyCore/Verifier/Datatypes/

- `BoogieGenerator.DataTypes.cs` - Translate Dafny datatypes into Boogie functions/axioms (constructors, equality, extensionality). Key: `AddDatatype`, `AddInductiveDatatypeAxioms`, `AddCoDatatypeDeclAxioms`, `AddDataTypeConstructor` [SOURCE_CODE]

## Source/DafnyCore/Verifier/Statements/

- `BoogieGenerator.TrAssignment.cs` - Translate Dafny assignments into Boogie statements. Key: `TrAssignment`, `ProcessLhss`, `TrAssignmentRhs`, `ProcessRhss`, `CheckLhssDistinctness` [SOURCE_CODE]
- `BoogieGenerator.TrCall.cs` - Translate Dafny call statements into Boogie call commands. Key: `TrCallStmt`, `ProcessCallStmt`, `AddReferencedMember` [SOURCE_CODE]
- `BoogieGenerator.TrForallStmt.cs` - Translate Dafny forall statements to two-branch Boogie encodings. Key: `TrForallStmt`, `TrForallStmtCall`, `TrForallAssign`, `TrForall_NewValueAssumption`, `TrForallProof` [SOURCE_CODE]
- `BoogieGenerator.TrLoop.cs` - Translate Dafny loops into Boogie while constructs with invariants. Key: `TrLoop`, `TrForLoop`, `TrWhileStmt`, `TranslateToLoopEntry` [SOURCE_CODE]
- `BoogieGenerator.TrPredicateStatement.cs` - Generates Boogie code for predicate statements (assert/assume/expect). Key: `TrPredicateStmt`, `TrAssertStmt`, `TrAssumeStmt`, `TrExpectStmt` [SOURCE_CODE]
- `BoogieGenerator.TrStatement.cs` - Translates Dafny statement AST nodes into Boogie commands for verification. Key: `BoogieGenerator`, `FrameVariablePrefix`, `TrStmt`, `TrBreakStmt`, `TrUpdateStmt` [SOURCE_CODE]
- `MatchVerifier.cs` - Translates Dafny match statements/expressions to Boogie verification code. Key: `MatchStmtVerifier`, `TrMatchStmt`, `TrMatchExpr`, `CtorInvocation`, `FillMissingCases` [SOURCE_CODE]
- `OpaqueBlockVerifier.cs` - Generates Boogie code for opaque blocks and checks their ensures. Key: `OpaqueBlockVerifier`, `EmitBoogie`, `OpaqueEnsuresDescription` [SOURCE_CODE]

## Source/DafnyDriver/

- `CliCompilation.cs` - Orchestrates an on-demand compilation + verification session used by the CLI, streaming verification results.. Key: `CliCompilation`, `CanVerifyResult`, `VerifyAllLazily`, `LineRange`, `FilterCanVerifies` [SOURCE_CODE]
- `CoverageReporter.cs` - Generate HTML verification coverage reports. Key: `CoverageReporter`, `SerializeVerificationCoverageReport`, `SerializeCoverageReports`, `HtmlReportForFile` [SOURCE_CODE]
- `DafnyCliTests.cs` - Test helper defining CLI-related default env vars and arguments. Key: `DafnyCliTests`, `ReferencedEnvironmentVariables`, `DefaultArgumentsForTesting`, `NewDefaultArgumentsForTesting` [TEST]
- `DafnyDoc.cs` - HTML documentation generator for Dafny programs. Key: `DafnyDoc`, `Info`, `DoDocumenting` [SOURCE_CODE]
- `DafnyNewCli.cs` - New CLI entrypoint and orchestration for constructing DafnyOptions, wiring commands, and invoking System.CommandLine parser. Key: `DafnyNewCli`, `RootCommand`, `ToolchainDebuggingHelpName`, `SetHandlerUsingDafnyOptionsContinuation`, `Execute` [CLI]

## Source/DafnyDriver/Commands/

- `BoogieExtractor.cs` - Extracts selected Dafny declarations into a Boogie program. Key: `BoogieExtractor`, `Extract`, `ExtractExpr`, `GetExtractName` [SOURCE_CODE]
- `FormatCommand.cs` - CLI command to format Dafny source files [CLI]
- `GenerateTestsCommand.cs` - CLI command to generate tests for coverage (experimental) [CLI]
- `MeasureComplexityCommand.cs` - CLI command to measure verification complexity and brittleness [CLI]
- `ResolveCommand.cs` - CLI command that parses and resolves Dafny files without verifying [CLI]
- `ServerCommand.cs` - CLI command to start the Dafny language server [CLI]
- `VerifyCommand.cs` - Defines the 'verify' CLI subcommand, registers verify-specific options, and coordinates reporting of verification results.. Key: `VerifyCommand`, `FilterPosition`, `HandleVerification`, `ReportVerificationSummary` [CLI]

## Source/DafnyDriver/Legacy/

- `SynchronousCliCompilation.cs` - Legacy synchronous CLI compilation pipeline that parses, verifies (via Boogie) and drives backend compilation for Dafny files. Key: `SynchronousCliCompilation`, `Run`, `GetDafnyFiles`, `ProcessFilesAsync`, `Translate` [SOURCE_CODE]

## Source/DafnyLanguageServer/

- `DafnyLanguageServer.cs` - Bootstraps and configures the Dafny Language Server integration. Key: `DafnyLanguageServer`, `WithDafnyLanguageServer`, `KillLanguageServerIfParentDies` [SOURCE_CODE]
- `LanguageServer.cs` - Entrypoint and bootstrap for the Dafny Language Server (LSP). Key: `LanguageServer`, `Start`, `VerifySnapshots` [SOURCE_CODE]

## Source/DafnyLanguageServer/Handlers/

- `DafnyDocumentSymbolHandler.cs` - LSP handler returning document symbols for a Dafny file. Key: `DafnyDocumentSymbolHandler`, `Handle`, `FromSymbol` [SOURCE_CODE]
- `DafnyHoverHandler.cs` - Provides hover content for Dafny LSP (diagnostics, verification metrics, symbols). Key: `DafnyHoverHandler`, `Handle`, `GetVerificationHoverContent`, `GetAssertionInformation` [SOURCE_CODE]
- `DafnyWorkspaceSymbolHandler.cs` - LSP workspace-symbols handler that searches project symbols. Key: `DafnyWorkspaceSymbolHandler`, `Handle`, `CreateRegistrationOptions` [SOURCE_CODE]

## Source/DafnyLanguageServer/Language/

- `GhostStateDiagnosticCollector.cs` - Collects LSP diagnostics marking ghost statements in source. Key: `GhostStateDiagnosticCollector`, `GhostStateSyntaxTreeVisitor`, `GetGhostStateDiagnostics` [SOURCE_CODE]
- `ImplicitFailingAssertionCodeActionProvider.cs` - Provides code actions to insert explicit assertions for failing implicit checks. Key: `ImplicitFailingAssertionCodeActionProvider`, `StatementInsertingCodeAction`, `ExplicitAssertionDafnyCodeAction`, `GetFarthestNodeBeforeWhichAssertionCanBeInserted` [SOURCE_CODE]
- `SyntaxTreeVisitor.cs` - Base visitor for Dafny AST nodes used by the language server. Key: `SyntaxTreeVisitor`, `VisitUnknown`, `Visit(Program)` [SOURCE_CODE]

## Source/DafnyLanguageServer/Language/Symbols/

- `SymbolTableFactory.cs` - Builds symbol lookup and declaration location tables for the LSP. Key: `SymbolTableFactory`, `DesignatorVisitor`, `SymbolDeclarationLocationVisitor`, `CreateFrom` [SOURCE_CODE]

## Source/DafnyLanguageServer/Plugins/

- `DafnyCodeActionHelpers.cs` - Utility routines for producing code-action edits and indentation helpers. Key: `DafnyCodeActionHelpers`, `GetIndentationBefore`, `GetMatchingEndToken`, `InsertAtEndOfBlock` [SOURCE_CODE]
- `DafnyCodeActionProvider.cs` - Base classes for LSP code-action providers that offer quick fixes. Key: `DafnyCodeActionProvider`, `DiagnosticDafnyCodeActionProvider`, `GetDafnyCodeActions`, `FindTokenRangeFromLspRange` [SOURCE_CODE]

## Source/DafnyLanguageServer/Workspace/

- `GutterIconAndHoverVerificationDetailsManager.cs` - Manage verification status trees for gutter icons and hover details in LSP. Key: `GutterIconAndHoverVerificationDetailsManager`, `UpdateTree`, `ReportImplementationsBeforeVerification`, `ReportAssertionBatchResult` [SOURCE_CODE]
- `IdeState.cs` - IDE workspace state and handlers for compilation events. Key: `IdeState`, `UpdateState`, `GetAllDiagnostics` [SOURCE_CODE]
- `ProjectManager.cs` - Manages per-project compilation, state updates and verification in the LSP server. Key: `ProjectManager`, `ProjectManager.StartNewCompilation`, `ProjectManager.VerifyEverythingAsync` [SOURCE_CODE]
- `ProjectManagerDatabase.cs` - Manages ProjectManager instances and maps documents to projects. Key: `ProjectManagerDatabase`, `GetProjectManager`, `OpenDocument/UpdateDocument/SaveDocument/CloseDocument`, `ImplicitProject` [SOURCE_CODE]
- `SymbolTable.cs` - Index of declarations and references for workspace navigation. Key: `SymbolTable`, `CreateFrom`, `GetDeclaration/GetReferences/GetDeclarationNode` [SOURCE_CODE]

## Source/DafnyLanguageServer/Workspace/Notifications/

- `VerificationDiagnosticsParams.cs` - LSP DTOs and verification-tree rendering logic for gutter diagnostics. Key: `VerificationStatusGutter`, `VerificationTree`, `RenderPerLineDiagnostics`, `TopLevelDeclMemberVerificationTree`, `LineVerificationStatus` [SOURCE_CODE]

## Source/DafnyServer/

- `CounterExampleProvider.cs` - Loads Boogie models from file and converts them to CounterExample objects. Key: `CounterExampleProvider`, `CounterExample` [SOURCE_CODE]
- `DafnyHelper.cs` - Helper used by server to parse, resolve, translate and run verification. Key: `DafnyHelper`, `Verify`, `CounterExample` [SOURCE_CODE]
- `Server.cs` - Server process handling verification commands and payload transport [CLI]
- `SuperLegacySymbolTable.cs` - Extracts and serializes symbol information for older clients. Key: `SuperLegacySymbolTable`, `CalculateSymbols`, `ResolveCallStatements`, `SymbolInformation`, `ReferenceInformation` [SOURCE_CODE]
- `VerificationTask.cs` - Serializable verification task payload and helpers to run/serialize it. Key: `VerificationTask`, `ReadTask`, `EncodeProgram` [SOURCE_CODE]

## Source/DafnyTestGeneration/

- `DafnyInfo.cs` - Extracts metadata from a Dafny program for test generation. Key: `DafnyInfo`, `DafnyInfoExtractor`, `GetReturnTypes`, `ClonerWithSubstitution`, `GetEnsures` [SOURCE_CODE]
- `FirstPass.cs` - Pre-checks program suitability for test generation. Key: `FirstPass`, `IsOk`, `TypeIsSupported`, `CallGraphBuilderCloner` [SOURCE_CODE]
- `PathBasedModifier.cs` - Instruments Boogie programs with assertions that fail for particular paths. Key: `PathBasedModifier`, `InitBlockVars`, `GeneratePaths`, `Path` [SOURCE_CODE]
- `ProgramModifier.cs` - Base utilities and visitors for modifying Boogie programs for testing. Key: `ProgramModifier`, `AnnotationVisitor`, `RemoveChecks`, `GetNewLocalVariable` [SOURCE_CODE]
- `TestGenerator.cs` - Generates test methods/classes from Dafny counterexamples. Key: `TestGenerator`, `GetTestMethodsForProgram`, `GetDeadCodeStatistics` [SOURCE_CODE]
- `TestMethod.cs` - Converts counterexamples into concrete test methods. Key: `TestMethod`, `EmitSynthesizeMethods`, `ExtractInputs`, `ExtractVariable` [SOURCE_CODE]
- `Utils.cs` - Utility helpers for test generation and Boogie program manipulation. Key: `Utils.Translate`, `Utils.Parse`, `Utils.DeepCloneProgram` [SOURCE_CODE]

## Source/DafnyTestGeneration/Inlining/

- `FunctionCallToMethodCallRewriter.cs` - Rewrites by-method function calls into explicit method calls. Key: `FunctionCallToMethodCallRewriter`, `PostResolve`, `CloneStmt` [SOURCE_CODE]
- `RemoveShortCircuitRewriter.cs` - Rewriter that eliminates short-circuit expressions by introducing temporaries. Key: `RemoveShortCircuitingRewriter`, `RemoveShortCircuit`, `CreateIf` [SOURCE_CODE]

## Source/IntegrationTests/TestFiles/LitTests/LitTest/HigherOrderIntrinsicSpecification/

- `ReadPreconditionBypass1.dfy.expect` - Expected verifier output for the ReadPreconditionBypass1 lit-test. Key: `ReadPreconditionBypass1.dfy(23,25)` [TEST]

## Source/IntegrationTests/TestFiles/LitTests/LitTest/cli/

- `defaultTimeLimit.dfy` - Integration lit test that verifies default verification time-limit behavior and normalizes timing output.. Key: `Foo`, `Ack` [TEST]

## Source/IntegrationTests/TestFiles/LitTests/LitTest/comp/

- `Arrays.dfy` - Integration lit test exercising arrays, multidimensional arrays, forall, coercions, and many array-related code paths.. Key: `Main`, `LinearSearch`, `PrintArray` [TEST]

## Source/IntegrationTests/TestFiles/LitTests/LitTest/dafny0/

- `OnDemandResolutionCycle.dfy.expect` - Expected diagnostics for OnDemandResolutionCycle lit test, covering cyclic dependency and undetermined-base-type errors. Key: `OnDemandResolutionCycle.dfy.expect` [TEST]
- `TypeInferenceRefresh.dfy` - Lit-style integration test exercising many type-inference behaviors after the 'type-system-refresh' change. Key: `FxF`, `CallF0`, `CallF1`, `ClassForOld`, `ToMultiset` [TEST]

## Source/IntegrationTests/TestFiles/LitTests/LitTest/expectations/

- `ExpectAndExceptions.dfy` - Integration lit test exercising assign-or-halt (expect) and exception/propagate-failure behaviors across multiple backends.. Key: `TestAssignOrHalt`, `Main` [TEST]

## Source/IntegrationTests/TestFiles/LitTests/LitTest/git-issues/

- `git-issue-2303.dfy.expect` - Expected resolver/type errors for git-issue-2303 lit test (captures specific pre-type error messages). Key: `git-issue-2303.dfy.expect` [TEST]
- `git-issue-3809.dfy` - Integration lit-style test exercising name collisions between generated Default and user-defined identifiers.. Key: `module m`, `datatype D`, `method Main` [TEST]
- `git-issue-4893.dfy` - Lit-style integration test verifying exported 'provides T' and import aliasing of a newtype. Key: `A`, `B`, `T` [TEST]
- `git-issue-6014.dfy` - Integration lit test that ensures generated identifiers are escaped correctly across compilers and compile-suffix cases.. Key: `Main`, `Main2`, `Main3` [TEST]
- `git-issue-6038.dfy` - Integration lit test that checks trait/class modifies/read frame behavior for a ghost function and const Repr. Key: `trait T`, `class C` [TEST]
- `git-issue-6164.dfy` - Lit-style integration test reproducing verification failures involving ghost sets, allocation, and function/frame behavior (GitHub issue 6164).. Key: `Example0`, `Wrapper`, `Node`, `Wrap`, `Example1` [TEST]
- `git-issue-697i.dfy` - lit-style integration test asserting resolver errors for non-compilable subset/newtype constraints. Key: `Main`, `Test` [TEST]
- `git-issue-697j.dfy` - lit-style integration test verifying compiler behavior for many subset/newtype/redirecting-type scenarios. Key: `Main`, `Test` [TEST]

## Source/IntegrationTests/TestFiles/LitTests/LitTest/lambdas/

- `MatrixAssoc.dfy` - Lit-style Dafny integration test proving matrix multiplication associativity lemmas. Key: `type Pos`, `function Sum_n`, `function mult`, `lemma mult_assoc` [TEST]

## Source/Scripts/

- `IEncoder.cs` - Interface for value encoders used by script utilities. Key: `IEncoder` [SOURCE_CODE]
- `SourceToBinary.cs` - CLI tool to serialize Dafny source AST to binary form [CLI]
- `SyntaxAstVisitor.cs` - Reflective visitor over Dafny AST types used by parser tooling. Key: `SyntaxAstVisitor`, `VisitTypesFromRoots`, `GetParseConstructor` [SOURCE_CODE]
- `SyntaxDeserializerGenerator.cs` - Generator that emits a SyntaxDeserializer for the Dafny AST [CLI]
- `SyntaxSchemaGenerator.cs` - Generates C# Roslyn syntax schema for Dafny AST types. Key: `SyntaxSchemaGenerator`, `GenerateAll`, `CheckExpectedTypesGenerated`, `GetCommand` [SOURCE_CODE]
- `TextEncoder.cs` - Text-based encoder implementing IEncoder to write escaped, human-readable output. Key: `TextEncoder`, `EscapeString` [SOURCE_CODE]

## Source/TestDafny/

- `MultiBackendTest.cs` - CLI-driven test harness that runs Dafny test files across resolvers and compilation backends and compares outputs to .expect/.check files.. Key: `ForEachCompilerOptions`, `FeaturesOptions`, `ForEachResolverOptions`, `MultiBackendTest`, `Main` [TEST]

## Source/XUnitExtensions/Lit/

- `DiffCommand.cs` - Windows-compatible diff command used by lit tests. Key: `DiffCommand`, `Run`, `Execute` [TEST]
- `OutputCheckCommand.cs` - Utility that verifies test output against CHECK directives in a file. Key: `OutputCheckCommand`, `CheckDirective`, `CheckRegexp / CheckLiteral / CheckNextRegexp / CheckNextLiteral / CheckNotRegexp / CheckNotLiteral`, `Execute` [TEST]
- `ShellLitCommand.cs` - Runs an external shell command for lit-style tests capturing IO and env. Key: `ShellLitCommand`, `Execute` [TEST]
