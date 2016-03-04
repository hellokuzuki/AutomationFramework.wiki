package com.au.transaction;


import java.sql.Timestamp;
import java.text.DateFormat;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Arrays;
import java.util.Date;
import java.util.List;

public class CheckTrans {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		
		String tr = "asdjiasdjiasdjiasdjiasdjiasdjivv, 2004-04-29T13:15:54, 10.00";
		List<String> li = Arrays.asList(tr.split("\\s*,\\s*"));
		String dr = "2004-04-30T13:15:54";
		
	    try {
	        DateFormat formatter;
	        DateFormat formatterday;
	        
	        formatter = new SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss");
	        formatterday = new SimpleDateFormat("yyyy-MM-dd");
	        
	        Date date = (Date) formatterday.parse(li.get(1));
	        Date setdate = (Date) formatterday.parse(dr);
	        
	        java.sql.Timestamp timeStampDate = new Timestamp(date.getTime());
	        java.sql.Timestamp timeStampDatenew = new Timestamp(setdate.getTime());
	        
	        
	        
	        System.out.println(date);
	        System.out.println(setdate);
	        
	        System.out.println(timeStampDate);
	        System.out.println(timeStampDatenew);
	        
//	        System.out.println(timeStampDate.(timeStampDatenew));
	        
	      } catch (ParseException e) {
	        System.out.println("Exception :" + e);
	      }
		
		System.out.println(li.get(1));
			    
	}

}
