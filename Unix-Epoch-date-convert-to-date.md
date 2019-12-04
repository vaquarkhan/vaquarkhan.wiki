				package exp_test;

				import java.util.*;
				import java.text.*;

				public class UnixEpoch {
				  public static void main(String[] args)
				   {
				   //Unix seconds
				   long unix_seconds =1560488400000l;//1568361586000l;
				   //convert seconds to milliseconds
				   Date date = new Date(unix_seconds); 
				   // format of the date
				   SimpleDateFormat jdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss z");
				   jdf.setTimeZone(TimeZone.getTimeZone("GMT-4"));
				   String java_date = jdf.format(date);
				   System.out.println("\n"+java_date+"\n");
				   }
				}
