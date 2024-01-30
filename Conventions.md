## <a id="General"></a>General C# code conventions
### Layout
- A maximum of one statement per line.
- A maximum of one assignment per statement.
- Indentation of 4 spaces, no tabs.
- Column limit: 120.
- Line break before opening brace.
- Line break between closing brace and `else`.
- Space after `if`/ `for`/ `while` etc., and after commas.
- No space after an opening parenthesis or before a closing parenthesis.
- One space between the operator and each operand of all other operators.
- Add at least one blank line between method definitions and property definitions.

### Comments
- Place the comment on a separate line, not at the end of a line of code.
- Insert one space between the comment delimiter (//) and the comment text.
- Do not insert one space between the comment delimiter (//) and the commented line of code.

### Naming

#### Do:
- Names of classes, methods, enumerations, public fields, public properties, namespaces: `PascalCase`.
- Names of local variables, parameters: `camelCase`.
- Names of private, protected, internal and protected internal fields and properties: `_camelCase`.
- Naming convention is unaffected by modifiers such as const, static, readonly, etc.
- Names of interfaces start with `I`, e.g. `IInterface`.
- Filenames and directory names are `PascalCase`, e.g. `MyFile.cs`.
- Choose easily readable identifier names, e.g. a property named `HorizontalAlignment` is more English-readable than `AlignmentHorizontal`.
- Favor readability over brevity, e.g. a property name `CanScrollHorizontally` is better than `ScrollableX` (an obscure reference to the X-axis).
- Use semantically interesting names rather than language-specific keywords for type names, e.g. `GetLength` is a better name than `GetInt`.

#### Do NOT:
- Use underscores, hyphens, or any other nonalphanumeric characters.
- Use Hungarian notation.
- Use identifiers that conflict with keywords of widely used programming languages.
- Use abbreviations or contractions as part of identifier names.
- Use any acronyms that are not widely accepted, and even if they are, only when necessary.

#### Argument:
- If the argument is a literal constant, and the same constant is used in multiple function calls in a way that tacitly assumes they're the same, use a named constant to make that constraint explicit, and to guarantee that it holds.
- Replace large or complex nested expressions with named variables.
- Consider using Named Arguments to clarify argument meanings at the call site.

### Namespace naming
- As with other naming guidelines, the goal when naming namespaces is creating sufficient clarity for the programmer using the framework to immediately know what the content of the namespace is likely to be.
- The following template specifies the general rule for naming namespaces: `<Company>.(<Product>|<Technology>)[.<Feature>][.<Subnamespace>]`
- Don't force file/folder layout to match namespaces.

### Calling delegates
- When calling a delegate, use `Invoke()` and use the null conditional operator - e.g. `SomeDelegate?.Invoke()`. This clearly marks the call at the callsite as 'a delegate that is being called'. The null check is concise and robust against threading race conditions.

### The `var` keyword
- Use of `var` is encouraged if it aids readability by avoiding type names that are noisy, obvious, or unimportant.
- When the type is obvious — e.g. `var apple = new Apple();`, or `var request = Factory.Create<HttpRequest>();`
- For transient variables that are only passed directly to other methods — e.g. 
```c#
var item = GetItem();
ProcessItem(item);
```

### Use of tuple as a return type
- In general, prefer a named class type over Tuple<>, particularly when returning complex types.

### Attributes
- Name custom attribute classes with the suffix "Attribute".
- Attributes should appear on the line above the field, property, or method they are associated with, separated from the member by a newline.
- Multiple attributes should be separated by newlines. This allows for easier adding and removing of attributes, and ensures each attribute is easy to search for.

### Structs and classes:
- Almost always use a class.
- Consider struct when the type can be treated like other value types — for example, if instances of the type are small and commonly short-lived or are commonly embedded in other objects.

### Class member ordering
**Group class members in the following order:**

- #### Nested classes, enums, delegates and events.
  - Static, const and readonly fields.
  - Fields and properties.
  - Constructors and finalizers.
  - Methods.

- #### Within each group, elements should be in the following order:
  - Public.
  - Internal.
  - Protected internal.
  - Protected.
  - Private.
- Where possible, group interface implementations together.

### Property styles
- For single line read-only properties, prefer expression body properties (`=>`) when possible.
- For everything else, use the older `{ get; set; }` syntax.

### Constants
- Variables and fields that can be made `const` should always be made `const`.
- If `const` isn't possible, `readonly` can be a suitable alternative.
- Prefer named constants to magic numbers.

### Exceptions
- Do **NOT** return error codes.
- Use the prefix "Try" and `bool` return type for methods implementing this pattern.

### String interpolation vs `String.Format()` vs `String.Concat` vs `operator+`
- In general, use whatever is easiest to read, particularly for logging and assert messages.
- Be aware that chained `operator+` concatenations will be slower and cause significant memory churn. This may be optimal for `const` strings.
- If performance is a concern, `StringBuilder` will be faster for multiple string concatenations.

### LINQ
- In general, prefer single line LINQ calls and imperative code, rather than long chains of LINQ. Mixing imperative code and heavily chained LINQ is often hard to read.
- Prefer member extension methods over SQL-style LINQ keywords — e.g. prefer `myList.Where(x)` to `myList where x`.

### Array vs List
- In general, prefer `List<>` over arrays for public variables, properties, and return types.
- Prefer `List<>` when the size of the container can change.
- Prefer arrays when the size of the container is fixed and known at construction time.
- Prefer array for multidimensional arrays.

### IEnumerable vs IList vs IReadOnlyList
- For inputs use the most restrictive collection type possible, for example IReadOnlyCollection / IReadOnlyList / IEnumerable as inputs to methods when the inputs should be immutable.
- For outputs, if passing ownership of the returned container to the owner, prefer IList over IEnumerable. If not transferring ownership, prefer the most restrictive option.

### Primary Constructors
Starting from C# 12, support for so-called primary constructors has been introduced, allowing the declaration of constructors whose parameters are accessible throughout the entire body of the class.

**Example:**
```c#
public readonly struct Distance(double dx, double dy)
{
    public readonly double Magnitude { get; } = Math.Sqrt(dx * dx + dy * dy);
    public readonly double Direction { get; } = Math.Atan2(dy, dx);
}
```

- Used exclusively in structs and records, assuming a single constructor with parameters.
- Explicit constructors are used in classes.


## <a id="Godot"></a>Godot Conventions
These conventions take precedence over [General C# code conventions](#General).

### `[Export]` Attribute
- It is recommended to place the `[Export]` attribute on the same line as the field or property declaration in cases where:
  - The field or property has no other attributes except `[ExportGroup]`, `[ExportSubgroup]`, and `[ExportCategory]`.
  - The property, along with its body, occupies a single line of code.

### `[GlobalClass]` Attribute
- It is recommended to use the `[GlobalClass]` attribute for custom nodes and resources if their use in the editor is implied.
- Consider inheritance hierarchy to group custom global classes in the editor interface.

### Inheritance
- To avoid assembly unloading errors, do not inherit from generic classes (generic interfaces are allowed).

### File and Directory Naming
- Filenames and directory names are `PascalCase`, e.g., `MyFile.cs`, even for `Godot` files like `.tscn`, `.tres`, etc.

### Use of Addons
- Addons written in `GDScript` should be adapted for use with `C#`. This can be achieved by:
  - Manually implementing addon logic in the game code.
  - Writing "Adapters" to avoid direct calls to `GDScript` functions using string literals of their identifiers.
- Addons that work only within the editor can be used **as is**.


## TOW Project-Specific Conventions
These conventions take precedence over [General C# code conventions](#General) and [Godot Conventions](#Godot).

### Namespaces
- Namespaces are `PascalCase`.
- Namespaces should follow the pattern: `<Module>[.<Feature>][.<Subnamespace>]`.
  - `Module` indicates the built-in subproject, such as `Tow`, `KludgeBox`, `AbroDraft`, `SomeOtherLibSources` or another module used and compiled to single assembly as-is, but potentially suitable for a separate library (assembly).
  - `Feature` indicates a common functional section of the subproject.
    - For classes derived from built-in `Godot` classes and represents simple game mechanic, `Feature` should be `Scripts`.
  - The use of `Subnamespace` is generally not recommended, especially with `Scripts`, but it can be safely employed to group a large number of similar classes, such as multiple subclasses of one class, as seen in the case of network packets or events.
- Namespace for scripts created in the `Godot` editor should be assigned manually after creation.
- Namespaces should depend on functional purpose rather than file system location. Disable `Namespace provider` feature for.
- In general, namespaces should not exceed a depth of 4 levels.

### File Structure
- All source code is stored in the `src` directory.
  - `src` directory **must not** be a namespace provider
- Pre-prepared scenes are stored in `Scenes`.
- Assets are stored in `Assets`, which includes:
  - `Audio` - for various sound files. It also includes:
    - `Music` - for music.
    - `Sounds` - for sounds.
  - `Textures` - for sprites, textures, and other images.
  - `Shaders` - for shaders.
- Subprojects (with their .csproj), if any, should be located at the root of the solution, and their source code should be excluded from the `TOW` project.

## Git

### Branching
- Development at **AbroGames** is primarily carried out in the main branch (`develop`).
- Separate branches are created for:
  - Major changes that introduce significant alterations to the game architecture.
  - Test changes that are not necessarily intended for inclusion in the main branch.
  - Demonstration changes that **SHOULD NOT** be merged into the main branch.


### Commit messages
- Plain text in English
- Line length not exceeding 72 characters. Line break should be done with a hyphen according to language rules.
- The first line, the header, should not exceed 50 characters.
- The header should start with a reference to the task number with a hashtag.
- The header should be written in the imperative form, as if giving orders to someone: "Add weapon name," not "Adds" or "Added."
- Do not put a period at the end of the header.

Message should be concise. It should clearly state what is done in this specific commit. It is encouraged to make several small, logically related commits instead of one large commit. Examples of good commit messages:
```
#625 Fix component label
#625 Add shotgun description
```