# Creating A Soulbound Extension

Now that you're done with [[Getting Started|Getting-Started]], it is time to make your extension.

Soulbound extensions implement `ISoulboundExtension` and are annotated with `@Extension`.
Soulbound uses the annotation to find your extension class, then creates an instance at runtime. This allows for soft dependencies.

# Annotation Loading

Loading this way has the advantage that you can keep all references to Soulbound in your extension, separate from your other code.
The plugin code will only get called when Soulbound is there, so it will never crash from missing classes.