## JavaParser parse Java syntax tree, helpful when refactor

<pre>
CompilationUnit cu = JavaParser.parse(new File(path), "UTF-8");
new MethodVisitor(path).visit(cu, null);

private static class MethodVisitor extends VoidVisitorAdapter {

        @Override
        public void visit(Parameter n, Object arg) {
            super.visit(n, arg);
        }
        @Override
        public void visit(ExpressionStmt n, Object arg) {
            if (n.toString().contains("session") &&
                    n.toString().contains("Mapper")) {
                // System.out.println("e:" + n + " bl:" + n.getBeginLine() + " el:" + n.getEndLine());
            }
            super.visit(n, arg);
        }
        @Override
        public void visit(MethodCallExpr n, Object arg) {
            super.visit(n, arg);
        }
    }
</pre>


## Jprofiler