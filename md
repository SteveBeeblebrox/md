# (c) Trin Wasinger 2021-2026
# Load using exec(__import__('requests').get('https://raw.githubusercontent.com/SteveBeeblebrox/md/refs/heads/dev/md').text)
%reset -f
@lambda _:_()
def md():
    import IPython, ast, regex, argparse
    def execexpr(script: str, globals: dict[str, object] = None, locals: dict[str, object] = None) -> object:
        stmts = list(ast.iter_child_nodes(ast.parse(script)))
        if not stmts:
            return None
        if isinstance(stmts[-1], ast.Expr):
            if len(stmts) > 1:
                exec(compile(ast.Module(body=stmts[:-1], type_ignores=[]), filename="<ast>", mode="exec"), globals, locals)
            return eval(compile(ast.Expression(body=stmts[-1].value), filename="<ast>", mode="eval"), globals, locals)
        else:
            return exec(script, globals, locals)
    def template(text: str, globals: dict[str, object] = None, locals: dict[str, object] = None) -> str:
        return regex.compile(r'\{\{(.+?)(?::(.*?))?\}\}', regex.DOTALL).sub(
            lambda m: f'''{(lambda arg: '' if arg is None else arg)(execexpr(m.group(1), globals, locals)):{(m.group(2) or '').strip()}}''',
            text
        )
    lines: list[str] = []
    @IPython.core.magic.register_line_magic
    def mdexport(line: str):
        parser = argparse.ArgumentParser('%mdexport', add_help=False, exit_on_error=False)
        parser.add_argument('-h', '--help', action='store_true', help='show this help message and exit')
        parser.add_argument('-f', '--file', type=str, help='write accumulated lines to FILE')
        parser.add_argument('-r', '--reset', action='store_true', help='clear accumulated lines')
        args = parser.parse_args(line.split())
        if args.help:
            parser.print_help()
            return
        if args.file is not None:
            with open(args.file, 'w') as file:
                file.writelines(f'{line}\n' for line in lines)
        if args.reset is not None:
            lines.clear()
        return
    @IPython.core.magic.register_line_cell_magic
    @IPython.core.magic.no_var_expand
    @IPython.core.magic.needs_local_scope
    def md(line: str, cell: str | None = None, *, local_ns: dict[str, object]):
        line = template(f'{line}\n{cell}' if cell is not None else line, globals(), local_ns)
        lines.append(line)
        display(IPython.display.Markdown(line))
del md
