# Close a feature

Moves what stays true from a `Verified` feature into `.specs/system/`, then removes its folder.
Requires no open gaps and the user's agreement. If `overview.md` does not exist yet, create it
from its template.

How changes are committed, integrated and merged belongs to the project. Do not run those
operations as part of closing unless the user or the repo rules ask for it.

1. **Check for concurrent changes.** For each file in `Affects`, compare the version the feature
   was based on with the latest one available, normally on the main branch. Reading it is enough.
   Keep independent changes. If the same rule, decision or check changed in both places, stop,
   show the original, current and proposed versions, and ask which should hold. Do the same if a
   file expected to be new already exists there. If a version cannot be read, say so and ask.
2. **Check the evidence.** It is valid only for the code it ran on. If the code has changed since,
   reopen the matrix rows it could affect and meet the conditions for `Verified` again.
3. **Update the domain files.** Use the `domain.md` template for a new one. Changed criteria keep
   their system ID. New `R` and `S` IDs each take the next unused number of their kind, counting
   the latest version too, and never a withdrawn one. Preserved ones stay as they are; update only
   their design and checks. Mark removed ones `(withdrawn)` and drop their design and verification
   entries. If the system must keep guaranteeing what replaced a removed rule, add that as a new
   requirement with its check. Translate the feature's local IDs everywhere they are cited,
   including test names or comments that use them.
4. **Update `overview.md`** if a domain was added or the architecture, a global rule, an
   end-to-end flow or the way to run the tests changed.
5. **Check the result.** Every active requirement has design coverage and one verification row,
   every named check exists, and no ID is duplicated, missing or cited after being withdrawn.
6. **Remove the feature folder** as the last change, only if its `Verified` version can be recovered
   from the project's history. Otherwise leave it and say so. A folder that still exists means the
   feature is not closed.
7. **Report** the added, changed and withdrawn IDs with their local origin, for example
   `R3 -> invoices.R8`, and where the `Verified` spec can be recovered.

If any step fails, restore the system files to how they were and keep the feature.

If the system files or the code change after closing but before delivery, repeat the checks in
steps 1, 2 and 5 using the checks now in `.specs/system/`. If a rule has to change, restore the
feature folder and continue the feature.
