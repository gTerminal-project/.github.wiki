## First Commands

You can run a command by entering it into the terminal [here](https://gterminal.is-a.dev/).  
  
Here you can find a list of the basic command gTerminal is shipped with:

### Main

| module | command | description | run the command |
|-|-|-|-|
| `main` | `this` | Open this project on github | [run `this`](https://gterminal.is-a.dev/?cmd=this) |
| `main` | `docs` | Open this page | [run `docs`](https://gterminal.is-a.dev/?cmd=docs) |
| `main` | `apidocs` | Open the api docs | [run `apidocs`](https://gterminal.is-a.dev/?cmd=apidocs) |
| `main` | `copy [<VALUE>]` | Retry to copy the last copied value or copy the given value if present | [run `copy HI`](https://gterminal.is-a.dev/?cmd=copy+HI) |
| `main` | `open <URL>` | Open the URL provided | [run `open docs`](https://gterminal.is-a.dev/?cmd=open+docs) |
| `main` | `help [<COMMAND>]` | Show all commands or description of a specific command | [run `help`](https://gterminal.is-a.dev/?cmd=help) |
| `main` | `do <COMMAND>` | Run the given command (why in the world would you want to type more??? makes no sense to use) | [run `do help`](https://gterminal.is-a.dev/?cmd=do+help) |
| `main` | `sleep <MS>` | Wait the given amount of ms | [run `sleep 1000`](https://gterminal.is-a.dev/?cmd=sleep+1000) |

### Modules

| module | command | description | run the command |
|-|-|-|-|
| `modules` | `modules add-repo <URL>` | Add a repo | [run `modules add-repo https://gterminal.is-a.dev/modules/repo.json`](https://gterminal.is-a.dev/?cmd=modules+add-repo+https%3A%2F%2Fgterminal.is-a.dev%2Fmodules%2Frepo.json) |
| `modules` | `modules remove-repo <ID>` | Remove a repo | [run `modules remove-repo main`](https://gterminal.is-a.dev/?cmd=modules+remove-repo+main) |
| `modules` | `modules install <ID>` | Install a module | [run `modules install main:google`](https://gterminal.is-a.dev/?cmd=modules+install+main:google) |
| `modules` | `modules remove <ID>` | Uninstall a module | [run `modules remove main:google`](https://gterminal.is-a.dev/?cmd=modules+remove+main:google) |

> [!NOTE]  
> gTerminal also has the "main"-repository installed, together with the previous listed modules in the "_"-repository.
> These commands are not listed here, please see [here](https://github.com/gTerminal-project/modules/blob/main/GeneratedDocs.md) for the corresponding API docs.

## Own Repo and modules

To see how to implement an own repo and module, see [here](https://gterminal.is-a.dev/docs/).
