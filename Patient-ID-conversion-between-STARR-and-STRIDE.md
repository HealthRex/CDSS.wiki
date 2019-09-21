STRIDE patient ID looks like this: `13498389`

STARR patient ID looks like this: `JCcdf815` ('JC' + hex(stride_id))

## Converting STARR to STRIDE patient ID:

  ### In Python:

    @staticmethod
    def convertPatIdToSTRIDE(starr_pat_id):
        return int(starr_pat_id[2:], 16)

  ### In BigQuery:

    CREATE TEMP FUNCTION HexToInt(hex_string STRING) AS (
      IFNULL(SAFE_CAST(CONCAT('0x', REPLACE(hex_string, ' ', '')) AS INT64), 0)
    );
    
    SELECT HexToInt(SUBSTR('JCcdf815', 3));

## Converting STRIDE to STARR patient ID:
  
  ### In Python:

    @staticmethod
    def convertPatIdToSTARR(stride_pat_id):
        return 'JC' + hex(stride_pat_id)[2:]

  ### In BigQuery:

    CREATE TEMP FUNCTION IntToHex(x INT64) AS (
      LTRIM(
      (SELECT STRING_AGG(FORMAT('%02x', x >> (byte * 8) & 0xff), 
                         '' ORDER BY byte DESC)
       FROM UNNEST(GENERATE_ARRAY(0, 7)) AS byte),
      '0'
      )
    );
    
    SELECT CONCAT('JC', IntToHex(13498389));

Python methods are under:
medinfo.dataconversion.starr_conv.STARRUtil

references:
https://stackoverflow.com/questions/46664776
https://stackoverflow.com/questions/51600209