# XML vs JSON Comparison

**1. Which format is more readable for a human, and why?**
JSON is generally easier and quicker to read. It is more compact because it doesn't require closing tags (like `</patient>`). XML is very "verbose" (wordy) because every piece of data requires an opening and closing tag. However, XML looks a bit like HTML, so it can feel familiar to web developers. Also, JSON does not require escaping `&` as `&amp;`, making it cleaner to read.

**2. Which format is more compact (smaller file size), and why?**
JSON is smaller. XML repeats the tag names for every single item (e.g., `<ward>Cardiology</ward>`), whereas JSON only writes the key once (`"ward": "Cardiology"`). Because JSON doesn't repeat the element names as closing tags, it saves a significant amount of bandwidth, especially when minified (stripped of spaces).

**3. How do the two formats handle data types (like numbers vs. text)?**
JSON has built-in data types. It knows `39.1` is a number and `true` is a boolean, so JavaScript can use them immediately. XML treats everything as text. In XML, `<observation>118</observation>` is just a string inside a tag; the browser doesn't automatically know it's a number unless you add an attribute like `type="number"`.

**4. How does XML handle repeated data (like multiple observations or allergies) compared to JSON?**
XML handles repeated data by wrapping them in a parent tag and repeating the child tags. JSON uses square brackets `[ ]` to create an array, which is much cleaner and maps directly to JavaScript arrays.

**5. Full paths to nested values**
`clinic.patients[0].observations[1].unit` (Value: "°C")

**6. Which format would you choose for a modern web application and why?**
JSON is the standard for modern web apps. JavaScript can parse JSON natively using `JSON.parse()`, making it incredibly fast and easy to turn data into usable objects. XML requires a specialized XML parser (like `DOMParser`) which is slower, more complex, and harder to write.