package lib;

import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;
import java.io.IOException;

import org.apache.poi.hssf.usermodel.HSSFCell;
import org.apache.poi.hssf.usermodel.HSSFRow;
import org.apache.poi.hssf.usermodel.HSSFSheet;
import org.apache.poi.hssf.usermodel.HSSFWorkbook;
import org.apache.poi.ss.usermodel.Cell;

public class ExcelDataConfig {

	/**
	 * Test file location.
	 */
	public String filelocation;

	/**
	 * Test file input object.
	 */
	public FileInputStream ipstr = null;

	/**
	 * Test file output object.
	 */
	public FileOutputStream opstr = null;

	/**
	 * Test file excel workbook(.xls) object.
	 */
	private HSSFWorkbook wb = null;
	
	/**
	 * Test file test sheet number.
	 */
	private enum sheetNumber {
		TESTCASES, HOME_PAGE, LOGIN_PAGE
	}
	
	/**
	 * Test file test sheet number.
	 */
	private enum colum {
		TESTCASES, HOME_PAGE, LOGIN_PAGE
	}

	/**
	 * Test file excel work sheet(.xls) object.
	 */
	private HSSFSheet ws = null;

	private int colNumberOfFlag = -1;

	/**
	 * Constructor
	 * 
	 * @param filelocation
	 *            [Test file location]
	 * @return [None]
	 */
	public ExcelDataConfig(String filelocation) {
		this.filelocation = filelocation;
		try {
			ipstr = new FileInputStream(filelocation);
			wb = new HSSFWorkbook(ipstr);
			ws = wb.getSheetAt(0);
			ipstr.close();
		} catch (Exception e) {
			System.out.println(e.getMessage());
		}
	}


	/**
	 * Get work sheet cell value.
	 * 
	 * @param [description]
	 * @param [description]
	 * @param [description]
	 * @return [description]
	 */
	public String getData(int sheetNumber, int row, int column) {

		ws = wb.getSheetAt(sheetNumber);

		String data = ws.getRow(row).getCell(column).getStringCellValue();

		return data;
	}

	/**
	 * Get number of Rows from .xls file's sheets.
	 * 
	 * @param wsName
	 *            [description]
	 * @return [description]
	 */
	public int getNoOfRows(String wsName) {
		int sheetIndex = wb.getSheetIndex(wsName);
		if (sheetIndex == -1)
			return 0;
		else {
			ws = wb.getSheetAt(sheetIndex);
			int rowCount = ws.getLastRowNum() + 1;
			return rowCount;
		}
	}

	/**
	 * Get number of Columns from .xls file's sheets.
	 * 
	 * @param wsName
	 *            [description]
	 * @return [description]
	 */
	public int getNoOfCols(String wsName) {
		int sheetIndex = wb.getSheetIndex(wsName);
		if (sheetIndex == -1)
			return 0;
		else {
			ws = wb.getSheetAt(sheetIndex);
			int colCount = ws.getRow(0).getLastCellNum();
			return colCount;
		}
	}

	/**
	 * Get Column number of to-run flag.
	 * 
	 * @param wsName
	 *            [description]
	 * @return [description]
	 */
	public int getNumOfToRunFlag(String wsName, String flagName) {
		int sheetIndex = wb.getSheetIndex(wsName);

		if (sheetIndex == -1) {

			return -1;

		} else {

			int colNum = getNoOfCols(wsName);

			HSSFRow Suiterow = ws.getRow(0);

			// Find the col number which contains flag keywords.
			for (int i = 0; i < colNum; i++) {
				if (Suiterow.getCell(i).getStringCellValue().equals(flagName.trim())) {
					colNumberOfFlag = i;
				}
			}

			if (colNumberOfFlag == -1) {
				return -1;
			}

			return colNumberOfFlag;
		}
	}

	public String getToRunFlagValue(int rowNum) {

		HSSFRow Suiterow = ws.getRow(rowNum);

		return Suiterow.getCell(colNumberOfFlag).getStringCellValue();

	}

	// To retrieve SuiteToRun and CaseToRun flag of test suite and test case.
	/**
	 * Get SuiteToRun and CaseToRun flag of test suite and test case.
	 * 
	 * @param [description]
	 * @param [description]
	 * @param [description]
	 * @return [description]
	 */
	public String retrieveToRunFlag(String wsName, String colName, String rowName) {

		int sheetIndex = wb.getSheetIndex(wsName);

		// If the sheet name doesn't exist, return null.
		if (sheetIndex == -1)
			return null;
		else {
			int rowNum = getNoOfRows(wsName);
			int colNum = getNoOfCols(wsName);
			int colNumber = -1;
			int rowNumber = -1;

			HSSFRow Suiterow = ws.getRow(0);

			// Find the col number which contains flag keywords.
			for (int i = 0; i < colNum; i++) {
				if (Suiterow.getCell(i).getStringCellValue().equals(colName.trim())) {
					colNumber = i;
				}
			}

			if (colNumber == -1) {
				return "";
			}

			if (0 <= colNumber) {
				for (int j = 0; j < rowNum; j++) {
					HSSFRow Suitecol = ws.getRow(j);
					System.out.println("2nd: " + Suitecol.getCell(colNumber).getStringCellValue());
					if (Suitecol.getCell(colNumber).getStringCellValue().equals(rowName.trim())) {
						rowNumber = j;
					}
				}

				if (rowNumber == -1) {
					return "error2";
				}
			}

			HSSFRow row = ws.getRow(rowNumber);
			HSSFCell cell = row.getCell(colNumber);

			if (cell == null) {
				return "error3";
			}
			String value = cellToString(cell);
			return value;
		}
	}

	// To retrieve DataToRun flag of test data.
	public String[] retrieveToRunFlagTestData(String wsName, String colName) {

		int sheetIndex = wb.getSheetIndex(wsName);
		if (sheetIndex == -1)
			return null;
		else {
			int rowNum = getNoOfRows(wsName);
			int colNum = getNoOfCols(wsName);
			int colNumber = -1;

			HSSFRow Suiterow = ws.getRow(0);
			String data[] = new String[rowNum - 1];

			for (int i = 0; i < colNum; i++) {
				if (Suiterow.getCell(i).getStringCellValue().equals(colName.trim())) {
					colNumber = i;
				}
			}

			if (colNumber == -1) {
				return null;
			}

			for (int j = 0; j < rowNum - 1; j++) {
				HSSFRow Row = ws.getRow(j + 1);
				if (Row == null) {
					data[j] = "";
				} else {
					HSSFCell cell = Row.getCell(colNumber);
					if (cell == null) {
						data[j] = "";
					} else {
						String value = cellToString(cell);
						data[j] = value;
					}
				}
			}
			return data;
		}
	}

	// To retrieve test data from test case data sheets.
	public Object[][] retrieveTestData(String wsName) {
		int sheetIndex = wb.getSheetIndex(wsName);
		if (sheetIndex == -1)
			return null;
		else {
			int rowNum = getNoOfRows(wsName);
			int colNum = getNoOfCols(wsName);

			Object data[][] = new Object[rowNum - 1][colNum - 2];

			for (int i = 0; i < rowNum - 1; i++) {
				HSSFRow row = ws.getRow(i + 1);
				for (int j = 0; j < colNum - 2; j++) {
					if (row == null) {
						data[i][j] = "";
					} else {
						HSSFCell cell = row.getCell(j);

						if (cell == null) {
							data[i][j] = "";
						} else {
							cell.setCellType(Cell.CELL_TYPE_STRING);
							String value = cellToString(cell);
							data[i][j] = value;
						}
					}
				}
			}
			return data;
		}

	}

	// To convert cell data to String
	public static String cellToString(HSSFCell cell) {
		int type;
		Object result;
		type = cell.getCellType();
		switch (type) {
		case 0:
			result = cell.getNumericCellValue();
			break;

		case 1:
			result = cell.getStringCellValue();
			break;

		default:
			throw new RuntimeException("Unsupportd cell.");
		}
		return result.toString();
	}

	// To write result In test data and test case list sheet.
	public boolean writeResult(String wsName, String colName, int rowNumber, String Result) {
		try {
			int sheetIndex = wb.getSheetIndex(wsName);
			if (sheetIndex == -1)
				return false;
			int colNum = getNoOfCols(wsName);
			int colNumber = -1;

			HSSFRow Suiterow = ws.getRow(0);
			for (int i = 0; i < colNum; i++) {
				if (Suiterow.getCell(i).getStringCellValue().equals(colName.trim())) {
					colNumber = i;
				}
			}

			if (colNumber == -1) {
				return false;
			}

			HSSFRow Row = ws.getRow(rowNumber);
			HSSFCell cell = Row.getCell(colNumber);
			if (cell == null)
				cell = Row.createCell(colNumber);

			cell.setCellValue(Result);

			opstr = new FileOutputStream(filelocation);
			wb.write(opstr);
			opstr.close();
		} catch (Exception e) {
			e.printStackTrace();
			return false;
		}
		return true;
	}

	// To write result In test suite list sheet.
	public boolean writeResult(String wsName, String colName, String rowName, String Result) {
		try {
			int rowNum = getNoOfRows(wsName);
			int rowNumber = -1;
			int sheetIndex = wb.getSheetIndex(wsName);
			if (sheetIndex == -1)
				return false;
			int colNum = getNoOfCols(wsName);
			int colNumber = -1;

			HSSFRow Suiterow = ws.getRow(0);
			for (int i = 0; i < colNum; i++) {
				if (Suiterow.getCell(i).getStringCellValue().equals(colName.trim())) {
					colNumber = i;
				}
			}

			if (colNumber == -1) {
				return false;
			}

			for (int i = 0; i < rowNum - 1; i++) {
				HSSFRow row = ws.getRow(i + 1);
				HSSFCell cell = row.getCell(0);
				cell.setCellType(Cell.CELL_TYPE_STRING);
				String value = cellToString(cell);
				if (value.equals(rowName)) {
					rowNumber = i + 1;
					break;
				}
			}

			HSSFRow Row = ws.getRow(rowNumber);
			HSSFCell cell = Row.getCell(colNumber);
			if (cell == null)
				cell = Row.createCell(colNumber);

			cell.setCellValue(Result);

			opstr = new FileOutputStream(filelocation);
			wb.write(opstr);
			opstr.close();

		} catch (Exception e) {
			e.printStackTrace();
			return false;
		}
		return true;
	}

}
