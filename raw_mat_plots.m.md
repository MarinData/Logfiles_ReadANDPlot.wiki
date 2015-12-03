The raw_mat_plots.m function plots the "raw.mat" files that is created after the "readLogFile_raw.m" is called upon.

### What to edit to make it run
- Edit the "date_time" to match the number from the log file
- Edit start_t to be the starting time ( can change this if a particular part of the set is interesting)
- Edit end_t to be end time ( can change this if a particular part of the set is interesting)

### Code example
   %% INPUT:-------------------------------------------------------------------   
date_time='20140814--0930';  % file ID   
% '20140814--0930' is haltbrekken run1 image folder   
start_t='09:30:49'; % start time   
end_t='12:15:49';   

% Change from 1 to 0 to only get transponder plot   
sflag=1;   % sflag=0: plot all data in file, else part of file  
tflag=0;   % selct which time to use in plots  
all=1;     % all=0: only NED plot, else all plots    
