     public static String getNewKey(String uniqueId)
     {
        GregorianCalendar calendar = new GregorianCalendar();
        calendar.set(GregorianCalendar.HOUR_OF_DAY, 0);
        calendar.set(GregorianCalendar.MINUTE, 0);
        calendar.set(GregorianCalendar.SECOND, 0);
        long refnumber = (System.currentTimeMillis() - calendar.getTimeInMillis()) / 1000;
        String strThreadName = Thread.currentThread().getName();
        int startIndex = strThreadName.indexOf("ExecuteThread: '") + 16;
        int endIndex = strThreadName.indexOf("'", startIndex);
        String threadNumber = "UN";
        if (startIndex >= 16 && endIndex > startIndex)
            threadNumber = strThreadName.substring(startIndex, endIndex);
        /*
         * The format of key is as follows: WIZNUM-XYPQ-DDMMYYYY-Number where WIZNUM - Wizard Number
         * (1DW01K) XY - Instance identifier (E.g 11, 12, 21, 22, 31, 32, 41, 42) PQ - Thread Number (Note
         * thread numbers can be single digit number) DD - Date (1-31) MM - Month (1-12) YYYY - Year Number -
         * Sequence Id starting from 1. This number will started back from 1 everyday. E.g:
         * 1DW01K-125-01102006-35092
         */
        SimpleDateFormat dateFormat = new SimpleDateFormat(DATE_PATTERN);
        return uniqueId + "-" + SERVER_IDENTIFIER + threadNumber + "-" + dateFormat.format(new Date())
                        + "-" + refnumber;
     }