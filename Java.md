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


## FileIO
<pre>
public interface IProcess<K> {
    void process(K value);
}

 public static void processFile(String filePath, IProcess<String> process) {
        File file = new File(filePath);

        LineIterator it = null;
        try {
            it = FileUtils.lineIterator(file, Constants.UTF_8);
            while (it.hasNext()) {
                process.process(it.nextLine());
            }
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            if (it != null) {
                it.close();
            }
        }
    }

    public static List<String> readFile(String filePath) {
        final List<String> lines = new ArrayList<String>();

        processFile(filePath, new IProcess<String>() {
            @Override
            public void process(String value) {
                lines.add(value);
            }
        });

        return lines;
    }

    public static boolean writeFile(String filePath, String text, boolean append) {
        BufferedWriter bw = null;
        try {
            bw = new BufferedWriter(new FileWriter(filePath, append));
            bw.append(text);
            return true;
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            if (bw != null) {
                try {
                    bw.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        }
        return false;
    }
</pre>


## XML
<pre>
       try {
            Element root = new SAXReader().read(.class.getResourceAsStream("l.xml"))
                    .getRootElement();

            @SuppressWarnings("unchecked")
            Iterator<Element> iter = root.elementIterator();
            while (iter.hasNext()) {
                Element elem = iter.next();
                SQL_TEMPLATE.put(elem.attributeValue("id"), elem.getTextTrim());
            }
        } catch (DocumentException e) {
            log.error(" error!");
        }
</pre>
