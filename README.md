# gUFO-XQuery 1.0 mapping

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/xquery10#`. Turtle prefix `xquery10`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.


This repository maps XQuery 1.0 onto XQuery 3.1. It is not a second XQuery language. The pinned text is XQuery 1.0: An XML Query Language (Second Edition), W3C Recommendation 14 December 2010, in `references/REC-xquery-20101214.html`. The modeled edition is the string in the `gufo-xquery31` spine comment at `c99fe3e18f7c6c388a0f9e24cd2f240938327009`: XQuery 3.1: An XML Query Language, W3C Recommendation 21 March 2017. The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is already a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.


```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `xquery10:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.


```
references/                    pinned edition (PDF files are gitignored)
ontology/foundational.ttl      Phase 1 spine. Imports gUFO and markup. No domain class yet
ontology/foundational-abox.ttl Phase 1 examples. Empty until the first class
ontology/clauses.ttl           leaf manifest, empty until the clause map
ontology/coverage.ttl          one Coverage- entry per leaf, none yet
ontology/extracted-manifest.txt  re-extraction of references/, absent until an edition is pinned
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map, written before any class
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

Write the clause map before adding a class. Generation declares no domain class. Do not fill the empty spine with a `gufo:Kind` of `gufo:Object`. For each construct that also exists in another ontology, record import, subclass, alignment, citation, or a shared third ontology in the module comment before the axiom. Modules of this specification import one another. Do not add classes to another specification's namespace.

Each later phase is one module, one A-box, one catalog, and one gate test. A normative production is encoded, or recorded with a rationale that names an expressivity limit.

## Event-B

The OWL modules are the whole formalization. The closure of `ontology/alignment.ttl` (`https://hiltonroscoe.com/ns/gufo/xquery10#alignment`) is that document, gUFO, and `https://hiltonroscoe.com/ns/gufo/markup#`. The spine also imports `https://hiltonroscoe.com/ns/gufo/xquery10#dl-signature`, which only names the classes a disjoint axiom mentions. Markup's README on `main` records that `https://hiltonroscoe.com/ns/gufo/markup#` stays unrefined, so this mapping has no Event-B theory to extend.

A machine may name a class only from that closure. These ontologies lie outside it: `https://hiltonroscoe.com/ns/gufo/xquery#`, `https://hiltonroscoe.com/ns/gufo/xpath31#`, `https://hiltonroscoe.com/ns/gufo/xdm#`, XML Schema, Functions and Operators, XQuery and XPath serialization, and the Formal Semantics of 14 December 2010. `markup:alignsWith` and the citation record are not imports. An error code would be a guard on the occurrence it disables, and that occurrence's class is outside the closure, so the code is not a development of its own. Data-model generation (2.2.1) and schema-import processing (2.2.2) sit outside the query-processing domain; their products are an XDM instance and in-scope schema definitions. No covered passage has both its occurrence class and a single determined after-state inside the closure. This repository adds no `eventb/` directory.

| Clause | Reading |
|---|---|
| 1 | `xquery10:XQuery10Language` and `xquery10:XQuery10Recommendation` are present together. The recommendation states the language, and the language extends XPath 2.0. |
| 2.1.1 | The static-context components are parts of one `xquery10:XQuery10StaticContext`. Analysis that relies on a component with no value raises XPST0001. That occurrence is `xquery31:QueryAnalysis`, declared on `https://hiltonroscoe.com/ns/gufo/xquery#`. |
| 2.1.2 | `xquery10:refersToStaticContext` links one dynamic context to one static context. Evaluation that relies on a component with no value raises XPDY0002. That occurrence is `xquery31:QueryRun`, declared on `https://hiltonroscoe.com/ns/gufo/xquery#`. |
| 2.2.3.1 | The leaf addresses `xquery31:QueryAnalysis`. No module here imports `https://hiltonroscoe.com/ns/gufo/xquery#`. The phase initializes the static context and then augments it from the prolog. It may raise a static error, a dynamic error, or a type error, declared on `https://hiltonroscoe.com/ns/gufo/xpath31#`. With the static typing feature off, the static type assigned to an expression is implementation-dependent. |
| 2.2.3.2 | The leaf addresses `xquery31:QueryRun`. Dynamic evaluation is enabled only after static analysis completes with no error, and it computes a value. That value is `xdm:Sequence`, declared on `https://hiltonroscoe.com/ns/gufo/xdm#`. |
| 2.5.4 | `xquery10:SequenceTypeMatching` is the derives-from judgment. It is inductive over schema types, and the coverage leaf already records that OWL 2 DL cannot state that induction. Schema types lie outside this closure. The judgment is not a phase. |
| 3.7 | The content parts of a direct element constructor are present together. A construction step yields a node, `xdm:Node` on `https://hiltonroscoe.com/ns/gufo/xdm#`. `xquery10:NodeConstructor` and `xquery10:DirectElementConstructor` stay distinct from that node. |
| 3.8 | The for, let, where, order by, and return clauses are present together as parts of one `xquery10:FlworExpression`. Each stage consumes a tuple stream and produces a different stream. The return stage produces `xdm:Sequence`. The clause classes are declared on `https://hiltonroscoe.com/ns/gufo/xquery#`. |
| 3.8.1 | The leaf addresses `xquery31:ForClause` and `xquery31:LetClause`. A for clause binds one item in turn. A let clause binds one sequence (`xdm:Sequence`). No module here reaches those classes. |
| 3.8.2 | The leaf addresses `xquery31:WhereClause`. The clause keeps the tuples for which a condition holds. No module here reaches that class. |
| 3.8.3 | The leaf addresses `xquery31:OrderByClause` and `xquery31:ReturnClause`. Order by reorders the stream. Return evaluates an expression for each surviving tuple and concatenates the results into one `xdm:Sequence`. |
| 3.9 | `xquery10:OrderedExpression` and `xquery10:UnorderedExpression` set the ordering mode of the nested expression. The mode is `xquery31:OrderingMode`, declared on `https://hiltonroscoe.com/ns/gufo/xquery#`. Under unordered mode the order of the resulting node sequence is implementation-dependent, and that sequence is `xdm:Sequence`. |
| 3.12.2 | The branches of `xquery10:TypeswitchExpression` are present together, and the first matching branch is the one that applies. The selected branch produces `xdm:Sequence`. This class leaves the derives-from judgment of clause 2.5.4 in `xquery10:SequenceTypeMatching`. |
| 3.12.7 | The Second Edition has no group by clause. The leaf records that absence. There is no 1.0 occurrence. |
| 3.13 | `xquery10:ValidateExpression` validates one element or document node against the in-scope schema definitions and yields a new node (`xdm:Node`). Those definitions are XML Schema. An operand that is not exactly one such node raises XQTY0030, a type error on `https://hiltonroscoe.com/ns/gufo/xpath31#`. |
| 3.14 | The effect of a pragma on `xquery10:ExtensionExpression` is implementation-defined. When every pragma is ignored, the value is the enclosed expression's value (`xdm:Sequence`). When that expression is absent, the clause raises XQST0079. |
| 4 | A prolog and one `xquery10:QueryBody` are present together as a main module. The leaf also addresses `xquery31:Query`, `xquery31:LibraryModule`, and `xquery31:Prolog`, declared on `https://hiltonroscoe.com/ns/gufo/xquery#`. The query body's value is one `xdm:Sequence`. |
| 4.1, 4.2, 4.10–4.12, 4.14, 4.16 | Each leaf addresses a declaration declared on `https://hiltonroscoe.com/ns/gufo/xquery#`: version, module, schema import, module import, namespace, variable, and option. No module here reaches that ontology. A variable's bound value is `xdm:Sequence`. The effect of an option is implementation-defined. A schema import's declarations are XML Schema. |
| 4.3–4.9, 4.13 | Each leaf addresses a setter, and the mode classes, declared on `https://hiltonroscoe.com/ns/gufo/xquery#`. The declaration initializes one static-context component during `xquery31:QueryAnalysis`. A second declaration of the same setter raises a static error (XQST0068, XQST0038, XQST0032, XQST0067, XQST0065, XQST0069, XQST0055, XQST0066). The declaration and the component stay distinct individuals. |
| 4.15 | `xquery10:FunctionDeclaration` adds a signature to the module. The occurrence is `xquery31:QueryAnalysis`. A second function with the same expanded name and arity raises XQST0034, a guard on that occurrence. The signature entry and the declaration stay distinct individuals. External calling conventions are implementation-defined. The function body computes `xdm:Sequence`. The 3.1 function item, `xdm:FunctionItem`, is outside this closure. |
| 5 | `xquery10:XQuery10Processor` is an object that analyzes a query and runs it. The processor, the query text, and the run stay distinct. The occurrences are `xquery31:QueryAnalysis` and `xquery31:QueryRun`. |
| 5.1 | `xquery31:MinimalConformance` is the constraint that a processor implements the language except the features marked optional. The clause also requires the XQuery 1.0 data model and the functions-and-operators library, both outside this closure. |
| 5.2.1 | `xquery10:SchemaImportFeature` inheres in one processor. A schema import is enabled only while the feature is in effect; otherwise the clause raises XQST0009. The import is `xquery31:SchemaImport`, and the imported declarations are schema components. |
| 5.2.2 | `xquery10:SchemaValidationFeature` inheres in one processor. A validate expression is enabled only while the feature is in effect; otherwise the clause raises XQST0075. The expression yields `xdm:Node`. |
| 5.2.3 | `xquery10:StaticTypingFeature` inheres in one processor. While it is in effect the processor applies the Formal Semantics of 14 December 2010 and reports type errors during static analysis. That recommendation is a citation, and its rules are not axioms here. Without the feature, raising a detected type error during analysis is implementation-dependent. |
| 5.2.4 | `xquery10:OptionalAxis` is the closed enumeration of the six optional axes, and `xquery10:FullAxisFeature` supports all six. Those facts stay in OWL. Which subset a processor without the feature supports is implementation-defined. A reference to an unsupported axis raises XPST0010 during `xquery31:QueryAnalysis`. |
| 5.2.5 | `xquery10:ModuleFeature` inheres in one processor. A module declaration or a module import is enabled only while the feature is in effect; otherwise the clause raises XQST0016. Those classes are `xquery31:ModuleDeclaration` and `xquery31:ModuleImport`. |
| 5.2.6 | `xquery10:SerializationFeature` inheres in one processor. Serialization converts an XDM instance to octets under the parameters of the serialization specification, which is outside this closure. How an implementation invokes serialization is implementation-defined. |
