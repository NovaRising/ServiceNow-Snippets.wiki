The following script can be used to find the index of a tab on the g_form and focus on that tab:

    // Do we have any tabs or does the user have tabbed forms on?
	   if(g_tabs2Sections.hasTabs()){
		   
		   //Find the tab index where work_notes resides.
		   var tab = g_tabs2Sections.findTabIndex('work_notes');
		   
		   // Bring the tab with the work notes in focus
		   g_tabs2Sections.setActive(tab); 
	   }

Credit: [https://snowpudding.wordpress.com/2014/10/02/demystifying-form-tabs/](https://snowpudding.wordpress.com/2014/10/02/demystifying-form-tabs/)