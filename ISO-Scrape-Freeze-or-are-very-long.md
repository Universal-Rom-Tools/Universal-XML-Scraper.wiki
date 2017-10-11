Scraping big file from the network can handle some problem.

I need to calculate some hash on these file, and with a network connection (it's worst in wifi) it "temporary" copy the file on local so it seems to freeze (but not in reality just very long to calculate).

There is several solution for that :  
1- Scrape you big file localy ;)  
2- In the scrape mode select "filename" instead of "CRC+filename" (The problem is it's a way far less precise... and you can, sometime, don't found a good match)  -> WARNING : your ISO filename must match a referenced ISO filename, not the game name
3- Use the "Experimental function" in the general option. Check the check box and put the "root path" from your PI (look at the exemple). So UXS ask your PI to calculate the MD5 Hash (the fastest one) and send him back in SSH... It's faster for big file, but slower for small file.