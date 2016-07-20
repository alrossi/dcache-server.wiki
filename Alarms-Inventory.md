**The following is a list of currently defined Alarms. For each, snippets of the code where they are raised are included for reference (line numbers of course could change).**

###    FATAL_JVM_ERROR

**`dmg.cells.nucleus.SystemCell.java`**, 351

    @Override
    public void uncaughtException(Thread t, Throwable e)
    {
        /* In case of fatal errors we shut down. The wrapper script
         * will restart the domain. Notice that there is no guarantee
         * that the fatal error will not reoccur during shutdown and
         * in that case the shutdown may fail. We may want to consider
         * refining the shutdown logic such that in recovers if the
         * fatal error reoccurs.
         */
        if (e instanceof VirtualMachineError) {
            _oomSafetyBuffer = null;
            kill();
            _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.FATAL_JVM_ERROR,
                                                    getCellDomainName(),
                                                    getCellName()),
                       "Restarting due to fatal JVM error", e);
            return;
        }

        Throwable root = Throwables.getRootCause(e);
        if (root instanceof FileNotFoundException) {
            if (root.getMessage().contains("Too many open files")) {
                _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.OUT_OF_FILE_DESCRIPTORS,
                                                        getCellDomainName(),
                                                        getCellName()),
                           "Uncaught exception in thread " + t.getName(),
                           e);
                return;
            }
        }

        _log.error("Uncaught exception in thread " + t.getName(), e);
    }

###    DOMAIN_STARTUP_FAILURE

**`org.dcache.boot.BootLoader.java`**, 159

    private static void handleFatalError(Object message, Args args) {
        String command = args.argv(0);
        if (CMD_START.equals(command)) {
            String logMessage;

            if (message instanceof RuntimeException) {
                logMessage = "Bug found, please report the following " +
                        "information to support@dcache.org";
            } else {
                logMessage = "Failure at startup: {}";
            }

            LoggerFactory.getLogger("root")
                .error(AlarmMarkerFactory.getMarker(PredefinedAlarm.DOMAIN_STARTUP_FAILURE,
                                                    NetworkUtils.getCanonicalHostName(),
                                                    args.toString()),
                        logMessage, message);
        } else {
            if (message instanceof RuntimeException) {
                getRootCause((RuntimeException)message).printStackTrace();
            } else {
                System.err.println(message);
            }
        }

        System.exit(1);
    }

###    OUT_OF_FILE_DESCRIPTORS

**`dmg.cells.nucleus.SystemCell.java`**, 361

    @Override
    public void uncaughtException(Thread t, Throwable e)
    {
        /* In case of fatal errors we shut down. The wrapper script
         * will restart the domain. Notice that there is no guarantee
         * that the fatal error will not reoccur during shutdown and
         * in that case the shutdown may fail. We may want to consider
         * refining the shutdown logic such that in recovers if the
         * fatal error reoccurs.
         */
        if (e instanceof VirtualMachineError) {
            _oomSafetyBuffer = null;
            kill();
            _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.FATAL_JVM_ERROR,
                                                    getCellDomainName(),
                                                    getCellName()),
                       "Restarting due to fatal JVM error", e);
            return;
        }

        Throwable root = Throwables.getRootCause(e);
        if (root instanceof FileNotFoundException) {
            if (root.getMessage().contains("Too many open files")) {
                _log.error(AlarmMarkerFactory.getMarker(PredefinedAlarm.OUT_OF_FILE_DESCRIPTORS,
                                                        getCellDomainName(),
                                                        getCellName()),
                           "Uncaught exception in thread " + t.getName(),
                           e);
                return;
            }
        }

        _log.error("Uncaught exception in thread " + t.getName(), e);
    }

###    LOCATION_MANAGER_FAILURE
###    DB_CONNECTION_FAILURE
###    HSM_SCRIPT_FAILURE
###    POOL_DOWN
###    POOL_DISABLED
###    POOL_SIZE
###    POOL_FREE_SPACE
###    BROKEN_FILE
###    CHECKSUM
###    INACCESSIBLE_FILE
###    FAILED_REPLICATION
###    RESILIENCE_SYNC_FAILURE