
Create a database event to remove user location every minute.


`CREATE EVENT `smartt_loc_rm` ON SCHEDULE EVERY 1 MINUTE STARTS '2015-09-23 14:11:35' ON COMPLETION NOT PRESERVE ENABLE DO DELETE  FROM smartt.user_locations WHERE TIMEDIFF( NOW( ) ,  time ) >= '00:01:00'`