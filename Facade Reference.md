The Caffeinated Modules package comes with a handy Facade to make creating and managing modules easy within your code.

- [`Module::all()`](#moduleall)
- [`Module::exists($slug)`](#moduleexistsslug)

---

#### Module::all()
Get all modules.

##### Returns
`Collection`

##### Example
```
$modules = Module::all();
```

---

#### Module::exists($slug)
Check if given module exists.

##### Parameters
- `$slug` (string) Module slug. *Required*.

##### Returns
`bool`

##### Example
```
if (Module::exists('blog')) {
    return 'Module "blog" exists!';
}
```