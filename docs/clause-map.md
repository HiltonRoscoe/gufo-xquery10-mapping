# XQuery 1.0 mapping clause map

This is a mapping, not a second XQuery language. Namespace `https://hiltonroscoe.com/ns/gufo/xquery10#`. Prefix `xquery10`. `tracks` is null. Members are empty. This item owns no citation-graph IRIs. XQuery 1.0 editions roll up under `gufo-xquery31`.

## Pin

XQuery 1.0: An XML Query Language (Second Edition), W3C Recommendation 14 December 2010. The file is `references/REC-xquery-20101214.html`, the W3C HTML at `https://www.w3.org/TR/2010/REC-xquery-20101214/`. That file records link-error corrections of 3 January 2011 and a revision of 7 September 2015. Those notes are not a new recommendation edition. The cited edition is the Second Edition of 14 December 2010.

The alignment target is `gufo-xquery31` at `c99fe3e18f7c6c388a0f9e24cd2f240938327009`. The modeled-edition string is the edition string in that pin's spine comment: `XQuery 3.1: An XML Query Language, W3C Recommendation 21 March 2017`.

## Edition test, before any axiom

The cited edition and the modeled edition are not the same document, the same edition, and the same date. The Second Edition is not an implementation-defined alternative. The strings do not match. Same edition is the only import, and only when no owner axiom is false. This row is not an import and not a subclass. The spine imports `http://purl.org/nemo/gufo#` and `https://hiltonroscoe.com/ns/gufo/markup#`. It also imports `https://hiltonroscoe.com/ns/gufo/xquery10#dl-signature`, which declares the 3.1 classes named by a disjoint axiom and states no axiom of those classes. It does not import `https://hiltonroscoe.com/ns/gufo/xquery#`. It does not import `https://hiltonroscoe.com/ns/gufo/coverage#`. It does not import `https://hiltonroscoe.com/ns/gufo/citation#`.

The citation record is `ontology/references.ttl`. It imports `https://hiltonroscoe.com/ns/gufo/citation#`. The reasoned modules do not. `markup:alignsWith` stays the markup property. This ontology does not redeclare it. This ontology does not re-own the XQuery 3.1 classes.

| Document | Cited edition | Modeled edition | Row |
|---|---|---|---|
| XQuery 1.0 Second Edition | XQuery 1.0: An XML Query Language (Second Edition), 14 December 2010 | XQuery 3.1: An XML Query Language, W3C Recommendation 21 March 2017, on `https://hiltonroscoe.com/ns/gufo/xquery#` | Not the same edition. Not an import. Where no owner axiom is false, use the 3.1 IRI. Where a named axiom is false, a new class in this namespace, `markup:alignsWith`, and the axiom named in the citation comment and on the alignment. |

## Where a 1.0 axiom is false of the 3.1 class

A named owner axiom of each of these classes is false of the 1.0 construct. The new class is not a subclass. The alignment module states `markup:alignsWith` and `owl:disjointWith`. The false axiom is an `rdfs:comment` on that triple.

| 1.0 clause | New class | 3.1 class | Named axiom |
|---|---|---|---|
| 1 | `xquery10:XQuery10Language` | `xquery31:XQuery31Language` | `skos:definition`: the formal language defined by the XQuery 3.1 recommendation, and it embeds XPath 3.1. Section 1 of the Second Edition says XQuery Version 1.0 is an extension of XPath Version 2.0. |
| 1 | `xquery10:XQuery10Recommendation` | `xquery31:XQuery31Recommendation` | `skos:definition`: the recommendation that states XQuery 3.1, dated 21 March 2017. This edition is 14 December 2010. |
| 2.1.1 | `xquery10:XQuery10StaticContext` | `xquery31:XQueryStaticContext` | `skos:definition`: it has every component of an XPath 3.1 static context. Section 2.1.1 of the Second Edition is the XPath 2.0 static context, with XPath 1.0 compatibility mode set to false, plus the XQuery setters. It does not have the XPath 3.1 components. |
| 3.8 | `xquery10:FlworExpression` | `xquery31:FlworExpression` | `skos:definition`: a stream of tuples from for, let, and window clauses, then filters, counts, groups, and orders that stream. Section 3.8 has for, let, where, order by, and return. It has no window clause, no count clause, and no group by clause. |
| 4.15 | `xquery10:FunctionDeclaration` | `xquery31:FunctionDeclaration` | `xquery31:declaresFunction` has range `xdm:FunctionItem`, and the definition says the function item is the XDM class. Section 4.15 adds the declared function to the function signatures of the module. A 1.0 function declaration does not define a function item. |
| 5 | `xquery10:XQuery10Processor` | `xquery31:XQueryProcessor` | `skos:definition`: it analyzes and evaluates the XPath 3.1 expressions the query embeds. Section 1 embeds XPath 2.0. |
| 5.2.1 | `xquery10:SchemaImportFeature` | `xquery31:SchemaAwareFeature` | `skos:definition`: one mode that accepts schema imports and validate expressions. Section 5.2.1 permits a schema import and does not permit a validate expression. |
| 5.2.2 | `xquery10:SchemaValidationFeature` | `xquery31:SchemaAwareFeature` | The same definition. Section 5.2.2 permits a validate expression and does not permit a schema import. |
| 2.1.2 | `xquery10:XQuery10DynamicContext` | `xquery31:XQueryDynamicContext` | `skos:definition`: it refers to one XQuery static context, and the class subclasses `xpath31:DynamicContext`. That dynamic context includes every static-context component. `xquery31:XQueryStaticContext` has every XPath 3.1 static-context component. A 1.0 dynamic context does not. |
| 3.7 | `xquery10:NodeConstructor` | `xquery31:NodeConstructor` | The class subclasses `xpath31:PrimaryExpression`, and that class subclasses `xpath31:Expression`. The expression comment says the value may contain function items, maps, and arrays. A 2010 value does not. |
| 3.7 | `xquery10:DirectElementConstructor` | `xquery31:DirectElementConstructor` | The class subclasses `xquery31:NodeConstructor`, and that chain reaches `xpath31:Expression`. The same value axiom. A direct element constructor is a node constructor. |
| 3.9 | `xquery10:OrderedExpression` | `xquery31:OrderedExpression` | The class subclasses `xpath31:PrimaryExpression`, which subclasses `xpath31:Expression`. The same value axiom. |
| 3.9 | `xquery10:UnorderedExpression` | `xquery31:UnorderedExpression` | The class subclasses `xpath31:PrimaryExpression`, which subclasses `xpath31:Expression`. The same value axiom. |
| 3.12.2 | `xquery10:TypeswitchExpression` | `xquery31:TypeswitchExpression` | The class subclasses `xpath31:SequenceTypeExpression`, which subclasses `xpath31:Expression`. The same value axiom. This class does not state the section 2.5.4 derives-from judgment. |
| 3.13 | `xquery10:ValidateExpression` | `xquery31:ValidateExpression` | The class subclasses `xpath31:Expression`. The same value axiom. |
| 3.14 | `xquery10:ExtensionExpression` | `xquery31:ExtensionExpression` | The class subclasses `xpath31:Expression`. The same value axiom. |
| 4 | `xquery10:QueryBody` | `xquery31:QueryBody` | The class subclasses `xpath31:Expression`. The same value axiom. |
| 5.2.3 | `xquery10:StaticTypingFeature` | `xpath31:StaticTypingFeature` | Qualified cardinality one of `gufo:inheresIn` on `xpath31:XPathProcessor`. That processor analyzes and evaluates XPath 3.1 expressions. A Second Edition feature does not inhere in that processor. The local feature inheres in one XQuery 1.0 processor, so it does not inhere in `xquery31:XQueryProcessor`. The Second Edition requires the static semantics of the Formal Semantics. The 3.1 ontology cites those rules and does not state them. |
| 5.2.5 | `xquery10:ModuleFeature` | `xquery31:ModuleFeature` | Qualified cardinality one of `gufo:inheresIn` on `xquery31:XQueryProcessor`. That processor evaluates XPath 3.1 expressions. That processor axiom is false of a 1.0 feature. |
| 5.2.6 | `xquery10:SerializationFeature` | `xquery31:SerializationFeature` | The same processor axiom. Serialization parameters stay with the serialization owner. |

## Same class: no owner axiom is false, so use the 3.1 IRI

These 1.0 constructs are the 3.1 class. This ontology does not declare them again.

| 1.0 clause | 3.1 IRI | Owner axiom that still holds |
|---|---|---|
| 3.8.1 | `xquery31:ForClause`, `xquery31:LetClause` | A for clause binds an item in turn. A let clause binds one sequence. |
| 3.8.2 | `xquery31:WhereClause` | A where clause keeps the tuples for which a condition holds. |
| 3.8.3 | `xquery31:OrderByClause`, `xquery31:ReturnClause` | An order by clause orders tuples. A return clause evaluates an expression for each tuple. |
| 4 | `xquery31:Query`, `xquery31:LibraryModule`, `xquery31:Prolog` | A main module is a prolog and one query body. A library module has a target namespace and no query body. The query body is a separate class. |
| 4.1 | `xquery31:VersionDeclaration` | A version declaration names the XQuery version of a module and may name an encoding. |
| 4.2 | `xquery31:ModuleDeclaration` | A module declaration names the target namespace of a library module. |
| 4.3 through 4.9 and 4.13 | `xquery31:BoundarySpaceDeclaration`, `xquery31:DefaultCollationDeclaration`, `xquery31:BaseUriDeclaration`, `xquery31:ConstructionDeclaration`, `xquery31:OrderingModeDeclaration`, `xquery31:EmptyOrderDeclaration`, `xquery31:CopyNamespacesDeclaration`, `xquery31:DefaultNamespaceDeclaration`, and the five mode classes | Each setter sets one static-context component that the Second Edition already has. The mode is not the expression. |
| 4.10 | `xquery31:SchemaImport` | A schema import names a schema whose declarations become visible. The schema types are not declared here. |
| 4.11 | `xquery31:ModuleImport` | A module import names a target namespace. A location hint is not a second module. |
| 4.12 | `xquery31:NamespaceDeclaration` | A namespace declaration binds a prefix for the module. |
| 4.14 | `xquery31:VariableDeclaration` | A variable declaration binds a name to an expression or an external value. |
| 4.16 | `xquery31:OptionDeclaration` | An option declaration passes a named option to the processor. |
| 5.1 | `xquery31:MinimalConformance` | Minimal conformance is the constraint that a processor implements the language except the features marked optional. It does not name the six optional axes. |
| 2.2.3.1 | `xquery31:QueryAnalysis` | Analysis reads one query, including its prolog. The text is not the event. |
| 2.2.3.2 | `xquery31:QueryRun` | A run executes one query and obtains one sequence. The text is not the event. |

## A 3.1 construct with no 1.0 delta

`xquery31:GroupByClause` is only an XQuery 3.1 construct. Its clause is 3.12.7 of the recommendation of 21 March 2017. Section 3.8 of the Second Edition has no group by clause. The leaf `3.12.7` is `recorded`. The rationale names that fact. The same fact holds, and no class is declared here, for the window clause, the count clause, the string constructor, the switch expression, the try/catch expression, the computed namespace constructor, the decimal-format declaration, annotations, the context-item declaration, the typed-data feature, and the higher-order function feature.

## Leaves with no 3.1 class of the same idea

- **2.5.4 SequenceType matching.** `xquery10:SequenceTypeMatching` states the Second Edition judgment. derives-from is true when the actual schema type is the expected type or is derived from it by restriction or extension. It is not true merely because the actual type is a member of a union expected type. The judgment is inductive. OWL 2 DL cannot state that induction, so the leaf is recorded. The rationale names that limit and the XQuery 3.1 Appendix J.2 difference: `element(*, U)` is true in 3.1 when the annotation is a member of union U, and false under this judgment. The typeswitch expression class does not close this leaf. No 3.1 class is this judgment, so there is no `markup:alignsWith` triple.
- **5.2.4 Full Axis Feature.** `xquery10:FullAxisFeature` is an optional mode of one XQuery 1.0 processor. `xquery10:OptionalAxis` is the closed set of six axes: ancestor, ancestor-or-self, following, following-sibling, preceding, and preceding-sibling. The feature supports all six. `xquery31:MinimalConformance` does not name those axes. No 3.1 class is this feature, so there is no `markup:alignsWith` triple and no subclass.

## Modules

| Module | Role |
|---|---|
| `ontology/foundational.ttl` | Spine. gUFO, markup, and the signature module. No domain class. |
| `ontology/dl-signature.ttl` | OWL 2 DL declarations of the 3.1 classes named by a disjoint axiom. No axiom of those classes. |
| `ontology/alignment.ttl` | The new classes, `markup:alignsWith`, and the 3.1 IRIs that are the same class. |
| `ontology/alignment-abox.ttl` | Examples for the new classes. |
| `ontology/references.ttl` | Citation record. Not in the reasoned graph. |
| `ontology/clauses.ttl` | The decision leaves. |
| `ontology/coverage.ttl` | One entry per decision leaf. |
