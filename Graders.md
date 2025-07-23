> [!WARNING]
> This project is still under active development and subject to change. While
> the goal is to change the pawtograder config format as little as possible, it
> is _not_ yet stable.

> [!TIP]
> The library exports a validation schema using [Zod][zod], rather than reading
> this wiki, you may find it more helpful to look at the 
> [definition][schema-file].

[zod]: https://zod.dev/
[schema-file]: https://github.com/neu-cs2000/pyret-autograder-pawtograder/blob/master/lib/schema.ts

Currently all graders available are defined in the `pyret-autograder` project
and conform to a subset of the expressivity allowed by the library to ensure 
that test-cases and artifacts are statically known and are able to still be 
represented, even if skipped.

> [!NOTE]
> Specific documentation for each grader still needs to be written, reference 
> the schema linked above for now.
