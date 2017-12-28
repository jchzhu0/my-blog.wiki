## Executors.newFixedThreadPool
<pre>
public static <T> void batchExecute(String jobName, final int threadSize, List<T> list, final IProcess<T> process, boolean wait) {
         final ExecutorService pool = Executors.newFixedThreadPool(threadSize);
         final int[] counts = { 0, list.size() };// [processed job #, total job #]
 
         try {
             for (final T t : list) {
 
                 pool.execute(new Runnable() {
                     @Override
                     public void run() {
                         process.process(t);
                         int tmp = (++counts[0]);
                         log.info(String.format("Processed %d jobs for %s, %.2f", tmp, jobName, (tmp +.0) / counts[1]));
                     }
                 });
             }
         } finally {
             pool.shutdown();
             log.info("Thread pool shut down for job " + jobName);
         }
 
         if (wait) {
             try {
                 pool.awaitTermination(Long.MAX_VALUE, TimeUnit.NANOSECONDS);
                 log.info("Thread pool terminate for job " + jobName);
             } catch (InterruptedException e) {
                 log.error("Thread pool terminate error for job " + jobName, e);
             }
         }
 
     }
</pre>
    public static <T> T timerExecute(String jobName, Callable<T> call, long waitMilliSeconds)
            throws InterruptedException, ExecutionException
        {
            ExecutorService executor = Executors.newSingleThreadExecutor();
            Future<T> future = executor.submit(call);
            T val = null;
            try
            {
                log.info("Started.." + jobName);
                val = future.get(waitMilliSeconds, TimeUnit.MILLISECONDS);
                log.info("Finished " + jobName);
            }
            catch (TimeoutException e)
            {
                future.cancel(true);
                log.warn("Terminated " + jobName);
            }
            executor.shutdownNow();
            
            return val;
        }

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


## EXCEL
<pre>
try {
            HSSFWorkbook workbook = new HSSFWorkbook(.class
                    .getResourceAsStream("template.xls"));
            HSSFSheet detailSheet = workbook.getSheet("detail");
            HSSFSheet summarySheet = workbook.getSheet("summary");
            if (detailSheet == null || summarySheet == null) {
                log.error("No detail");
            }
            
            // hyper link style
            HSSFCellStyle hyperLinkStyle = workbook.createCellStyle();
            HSSFFont hyperCellFont = workbook.createFont();
            hyperCellFont.setUnderline((byte) 1);
            hyperCellFont.setColor(HSSFColor.BLUE.index);
            hyperLinkStyle.setFont(hyperCellFont);
            
            HSSFRow row = sheet.createRow(rowCount++);
            int cellCount = 0;
            row.createCell(cellCount++).setCellValue(updateDateString);

            HSSFCell backfillLink = row.createCell(cellCount++);
            backfillLink.setCellType(HSSFCell.CELL_TYPE_FORMULA);
            backfillLink.setCellFormula(String.format("HYPERLINK(\"%s\",\"%d\")", retail.getLink(),
                        retail.getId()));
            backfillLink.setCellStyle(hyperLinkStyle);

            // write to tmp file
            reportTmpStream = new FileOutputStream(reportTmpPath);
            workbook.write(reportTmpStream);
            reportTmpStream.flush();
            reportTmpStream.close();
</pre>


## ThreadPool
<pre>
        final ExecutorService pool = Executors.newFixedThreadPool(threadSize);
        final int[] counts = { 0, list.size() };// [processed job #, total job #]

        try {
            for (final T t : list) {

                pool.execute(new Runnable() {
                    @Override
                    public void run() {
                        process.process(t);
                        int tmp = (++counts[0]);
                        log.info(String.format("Processed %d jobs for %s, %.2f%", tmp, jobName, (tmp * 100.) / counts[1]));
                    }
                });
            }
        } finally {
            pool.shutdown();
            log.info("Thread pool shut down for job " + jobName);
        }

        if (wait) {
            try {
                pool.awaitTermination(Long.MAX_VALUE, TimeUnit.NANOSECONDS);
                log.info("Thread pool terminate for job " + jobName);
            } catch (InterruptedException e) {
                log.error("Thread pool terminate error for job " + jobName, e);
            }
        }
</pre>




	public static HttpEntity<byte[]> export(String tmpFilePath, String showName)
	    {
	        log.info("tmpFilePath {}", tmpFilePath);
	        InputStream fileStream = null;
	        byte[] document = new byte[0];
	        try
	        {
	            fileStream = new FileInputStream(tmpFilePath);
	            document = IOUtils.toByteArray(fileStream);
	        }
	        catch (IOException e)
	        {
	            log.error(e);
	        }
	        finally
	        {
	            if (fileStream != null)
	            {
	                try
	                {
	                    fileStream.close();
	                }
	                catch (IOException e)
	                {
	                    log.error(e);
	                }
	            }
	        }
	        
	        HttpHeaders header = new HttpHeaders();
	        header.setContentType(MediaType.APPLICATION_OCTET_STREAM);
	        header.set(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=" + showName);
	        header.setContentLength(document.length);
	        
	        return new HttpEntity<byte[]>(document, header);
	    }