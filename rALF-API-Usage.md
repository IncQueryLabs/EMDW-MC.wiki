#rALF API Usage

## Introduction

The EMDW-MC project uses a simplified version of the ALF language to define the dynamic behavior of xtUML models. The rALF parser and generator API can be used to parse these action code segments, and generate C++ code fragments based off of them.

The usage of these API classes relies on the [Google Guice](https://github.com/google/guice/wiki/GettingStarted) dependency injection framework.
## rALF API classes

### IReducedAlfParser

```java
public interface IReducedAlfParser {
    /**
     * Creates a rALF AST based on the specified rALF code.
     * @param behavior
     * @return
     */
    public Statements parse(String behavior);
    
    /**
     * Extracts the rALF code from a specified OpaqueBehavior instance, and creates the corresponding rALF AST.
     * @param behavior
     * @return
     */
    public Statements parse(OpaqueBehavior behavior);
    
}
```
### IReducedAlfGenerator

```java
public interface IReducedAlfGenerator {
    /**
     * Returns tha map that contains C++ snippets and their corresponding rALF fragments.
     * @return
     */
    public Map<String,String> getSnippetMap();
    
    /**
     * Creates a C++ snippet based on the defined rALF code using the provided rALF parser.
     * @param behavior String containing the rALF code
     * @param parser Parser used for parsing the rALF code
     * @return
     */
    public String createSnippet(String behavior, IReducedAlfParser parser);
    
    /**
     * Creates a C++ snippet based on the the rALF code, which is contained by the specified opaque behavior 
     * using the provided rALF parser.
     * @param behavior Opaque behavior containing the rALF code
     * @param parser Parser used for parsing the rALF code
     * @return
     */
    public String createSnippet(OpaqueBehavior behavior, IReducedAlfParser parser);
    
    /**
     * Creates a C++ snippet based on a given rALF AST.
     * @param rootElement
     * @return
     */
    public String createSnippet(EObject rootElement);  
}
```

## Examples

### Example Injector Provider

```java
public class ReducedAlfLanguageJUnitInjectorProvider extends ReducedAlfLanguageInjectorProvider {

    @Override
    protected Injector internalCreateInjector() {

        // register default ePackages
        if (!Resource.Factory.Registry.INSTANCE.getExtensionToFactoryMap().containsKey("ecore"))
            Resource.Factory.Registry.INSTANCE.getExtensionToFactoryMap().put("ecore",
                    new org.eclipse.emf.ecore.xmi.impl.EcoreResourceFactoryImpl());
        if (!Resource.Factory.Registry.INSTANCE.getExtensionToFactoryMap().containsKey("xmi"))
            Resource.Factory.Registry.INSTANCE.getExtensionToFactoryMap().put("xmi",
                    new org.eclipse.emf.ecore.xmi.impl.XMIResourceFactoryImpl());
        if (!Resource.Factory.Registry.INSTANCE.getExtensionToFactoryMap().containsKey("xtextbin"))
            Resource.Factory.Registry.INSTANCE.getExtensionToFactoryMap().put("xtextbin",
                    new org.eclipse.xtext.resource.impl.BinaryGrammarResourceFactoryImpl());
        if (!EPackage.Registry.INSTANCE.containsKey(org.eclipse.xtext.XtextPackage.eNS_URI))
            EPackage.Registry.INSTANCE.put(org.eclipse.xtext.XtextPackage.eNS_URI,
                    org.eclipse.xtext.XtextPackage.eINSTANCE);

        //Create the base rALF module
        Module runtimeModule = (Module) new com.incquerylabs.uml.ralf.ReducedAlfLanguageRuntimeModule();

        //create a new module that binds the API classes
        Module customizations = new Module() {
            @Override
            public void configure(Binder binder) {
                binder.bind(IUMLContextProvider.class).toInstance(new TestUMLContextProvider());
                binder.bind(ReducedAlfSnippetCompiler.class).toInstance(new ReducedAlfSnippetCompiler());
                binder.bind(IReducedAlfGenerator.class).to(ReducedAlfGenerator.class);
                binder.bind(IReducedAlfParser.class).to(ReducedAlfParser.class);
            }
        };

        //create a new injector based off the modules
        return Guice.createInjector(runtimeModule, customizations);
    }

}
```
### Example Test Case

```java
class ExampleTest {
	// Injector that creates the parser and the generator
	Injector injector;
	IReducedAlfGenerator generator
	IReducedAlfParser parser

	@Before
	def void init() {
		// Get an injector instance from the provider defined by the user
		// In this provider, we can define that certain which interface is implemented by which class. 
		// If the specified interface is required, the injector will then create an instance of the specified class. 
		var provider = new ReducedAlfLanguageJUnitInjectorProvider();
		injector = provider.injector
		generator = injector.getInstance(IReducedAlfGenerator)
		parser = injector.getInstance(IReducedAlfParser)

	}

	@Test
	def exampleTestCase() {
		snippetCompilerTest(
		'''
		Integer x = (1 + 2) * 3 + -4;
		++x;
		Integer y = x;
		y = x - 15;
		if ((x > 3) && !(y < -5)) {
			x--;
		}''', '''
		PrimitiveTypes::Integer x = (1 + 2) * 3 + -4;
		++x;
		PrimitiveTypes::Integer y = x;
		y = x - 15;
		if ((x > 3) && !(y < -5)) {
			x--;
		}''')
	}

	def snippetCompilerTest(String input, String expected) {
		//the usage of the generator can be seen here.
		val snippet = generator.createSnippet(input, parser)
		assertEquals("The created snippet does not match the expected result", expected, snippet)
	}
}
```

