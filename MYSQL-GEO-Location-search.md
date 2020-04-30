				SELECT
				  id ,latitude,longitude,pinCode,city,country,(
					3959 * acos (
					  cos ( radians(18.46951) )
					  * cos( radians( latitude ) )
					  * cos( radians( longitude ) - radians(<Search_longitude>) )
					  + sin ( radians(<Search_latitude>) )
					  * sin( radians( latitude ) )
					)
				  ) AS distance
				FROM TABLE_NAME
				HAVING distance < 30
				ORDER BY distance
				LIMIT 0 , 20;



find the closest 20 locations that are within a radius of 30 miles to the 18.46951, 73.88898 coordinate.
Search in Mile if want search by kilometers instead of miles, replace 3959 with 6371

