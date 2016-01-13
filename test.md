package readExcelData;

import java.util.Arrays;

import lib.ExcelDataConfig;

public class ReadExcelData {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		ExcelDataConfig excel = new ExcelDataConfig(System.getProperty("user.dir") + "\\src\\main\\java\\excelfiles\\TestData.xls");
		
		System.out.println(excel.getData(1, 0, 0));
		
		System.out.println(excel.getNoOfRows("Sheet1"));
		
		System.out.println(excel.getNoOfCols("Sheet1"));
		
		System.out.println(excel.getNumOfToRunFlag("Sheet1","flag"));
		
		System.out.println(excel.getToRunFlagValue(1));
		
		System.out.println(Arrays.toString(excel.retrieveToRunFlagTestData("sheet1","flag")));
		
		
	}

}
