[MultiBackend driver](https://github.com/KDK-Alli/NDL-VuFind/blob/master/web/Drivers/MultiBackend.php) enables use of multiple ILS's with VuFind without changes to the ILS drivers. It requires that record IDs from each backend system contain a unique prefix (e.g. name.123). When a request for e.g. holdings information is made, MultiBackend will choose the correct ILS driver according to the prefix. It will also take care of stripping any prefixes from the requests before they are passed on to the ILS drivers and adding them back to the responses received from ILS's.

User authentication and other functions are handled similarly. By default patron login happens with the default driver set up in ini file. To enable login into multiple backends would require adding bit more logic so that the user id (barcode?) would be prefixed with the correct prefix. This might be easy if, for instance, barcodes are used and each library has a distinct prefix in their barcode. In other cases it would be possible to let the user choose the institution and add the prefix accordingly.

Configuration of MultiBackend is in [MultiBackend.ini](https://github.com/KDK-Alli/NDL-VuFind/blob/master/web/conf/MultiBackend.ini). General settings define only the default driver to be used when a patron is logging in and the patron ID does not have a known prefix. The Drivers section provides mappings between prefixes and ILS drivers.

To make it possible to handle getConfig call properly, record ID has been added to [CataLogConnection](https://github.com/KDK-Alli/NDL-VuFind/blob/master/web/CatalogConnection.php)::checkFunction() and the calls to it in [Hold](https://github.com/KDK-Alli/NDL-VuFind/blob/master/web/services/Record/Hold.php), [HoldLogic](https://github.com/KDK-Alli/NDL-VuFind/blob/master/web/sys/HoldLogic.php) and [HoldLogicTitle](https://github.com/KDK-Alli/NDL-VuFind/blob/master/web/sys/HoldLogicTitle.php).

ILS Drivers use DriverName_prefix.ini for their configuration if passing the ini file name is supported in the driver's constructor.

Sample config.ini:

    [Catalog]
    driver         = MultiBackend
    holds_mode     = driver

    [Authentication]
    method         = ILS
    
Sample MultiBackend.ini for three ILS's:

    [General]
    ; Driver used by default if the source cannot be determined
    defaultDriver = jykdok
    ; Driver used by default in login
    defaultLoginDriver = jykdok

    ; Backends

    [jykdok]
    ; Driver class
    driver = 'VoyagerRestful'
    ; Whether this backend can be used for user login 
    login = true

    [fenno]
    driver = 'VoyagerRestful'
    login = true

    [vaski]
    driver = AxiellWebServices
