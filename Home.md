Welcome to the poi-excel-utils wiki!

##Read example

- Target excel


- Code for processing

		ExcelReadSheetProcessor<TestBean> sheetProcessor = new ExcelReadSheetProcessor<TestBean>() {
            public void beforeProcess(ExcelReadContext<TestBean> context) {
            }
            public void process(ExcelReadContext<TestBean> context, List<TestBean> list) {
              //TODO process your result list
            }
            public void onExcepton(ExcelReadContext<TestBean> context, RuntimeException e) {
                throw e;
            }
            public void afterProcess(ExcelReadContext<TestBean> context) {
            }
        };

        ExcelReadFieldMapping fieldMapping = new ExcelReadFieldMapping();
        fieldMapping.put("A", "byteField");
       	//ignore some code here....
        fieldMapping.put("J", null, new ExcelReadCellProcessor() {
            public Object process(ExcelReadContext<?> context, Cell cell, ExcelCellValue cellValue) {
                return cellValue.getStringValue();//you can modify the value here.
            }
        });
        ExcelReadCellValueMapping valueMapping = new ExcelReadCellValueMapping();
        valueMapping.put("Please select", null);
        valueMapping.put("Option1", TestEnum.AA.toString());
        valueMapping.put("Option2", TestEnum.BB.toString());
        valueMapping.put("Option3", TestEnum.CC.toString());
        fieldMapping.put("K", "enumField2", valueMapping, false);

        sheetProcessor.setSheetIndex(0);// required.it can be replaced with 'setSheetName(sheetName)';
        sheetProcessor.setRowStartIndex(1);// not necessary ,but always set
        // sheetProcessor.setRowEndIndex(3);// not necessary
        sheetProcessor.setTargetClass(TestBean.class);// required
        sheetProcessor.setFieldMapping(fieldMapping);// required
        sheetProcessor.setPageSize(2);// not necessary
        // not necessary
        sheetProcessor.setRowProcessor(new ExcelReadRowProcessor<TestBean>() {
            public TestBean process(ExcelReadContext<TestBean> context, Row row, TestBean t) {
                return t;
            }
        });
        ExcelUtils.readInputStreamToObject(in, sheetProcessor);


##Write example

- Template excel


- Code for processing
 
        InputStream excelTemplate = WriteDemo2.class.getResourceAsStream("/excel/xlsx/template_file2.xlsx");
        URL url = WriteDemo2.class.getResource("/");
        final String outputFilePath = url.getPath() + "output_file2.xlsx";
        File outputFile = new File(outputFilePath);
        outputFile.createNewFile();
        FileOutputStream output = new FileOutputStream(outputFile);

        final AtomicLong rowIndex = new AtomicLong(0);
        ExcelWriteSheetProcessor<TestBean> sheetProcessor = new ExcelWriteSheetProcessor<TestBean>() {
            public void beforeProcess(ExcelWriteContext<TestBean> context) {
            }
            public List<TestBean> getDataList(ExcelWriteContext<TestBean> context) {
                int pageSize = 10;
                List<TestBean> list = pageQuery(rowIndex.longValue(), pageSize);
                rowIndex.getAndAdd(pageSize);
                return list;
            }
            public Row process(ExcelWriteContext<TestBean> context, TestBean t, Row row) {
                return row;
            }
            public void onException(ExcelWriteContext<TestBean> context, RuntimeException e) {
                   throw e;
            }
            public void afterProcess(ExcelWriteContext<TestBean> context) {
            }
        };
        ExcelWriteFieldMapping fieldMapping = new ExcelWriteFieldMapping();
        fieldMapping.put("C", "byteField");
       	//ignore some code here....
        fieldMapping.put("L", "enumField1", new ExcelWriteCellProcessor<TestBean>() {
            public Cell process(ExcelWriteContext<TestBean> context, TestBean t, Cell cell) {
                if (t.getEnumField1() == null) {
                    cell.setCellValue("Please select");
                }
                return cell;
            }
        });
        ExcelWriteCellValueMapping kValueMapping = new ExcelWriteCellValueMapping();
        kValueMapping.put(null, "Please select");
        kValueMapping.put(TestEnum.AA.toString(), "Option1");
        kValueMapping.put(TestEnum.BB.toString(), "Option2");
        kValueMapping.put(TestEnum.CC.toString(), "Option3");
        fieldMapping.put("M", "enumField2", kValueMapping);

        sheetProcessor.setSheetIndex(0);
        sheetProcessor.setRowStartIndex(1);// not necessary ,but always set
        sheetProcessor.setFieldMapping(fieldMapping);// required
        sheetProcessor.setTemplateRowIndex(1);// not necessary
        ExcelUtils.writeObjectToOutputStream(excelTemplate, output, sheetProcessor);


- Writting result

