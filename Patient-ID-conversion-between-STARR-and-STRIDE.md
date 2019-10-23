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
        return 'JC' + hex(stride_pat_id)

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


===============================================

## Example STARR SQL query used to generate the deidentified tables we access

    select 
         rit_uid,
       cast (p.order_proc_id+offset_order_id as number) AS order_proc_id_coded,
       cast (case when p.pat_enc_csn_id is null then null else p.pat_enc_csn_id+offset_pat_enc_csn_id end as number) AS pat_enc_csn_id_coded,
        jitter_date(p.ordering_date, jitter, mindate, maxdate) AS ordering_date_jittered, 
        ot.name AS order_type,
        p.proc_id,
        p.proc_code,
        p.description,
        p.display_name,
        p.cpt_code,
        oc.name AS order_class,
        cast(   case when authrzing_prov_id is null then null else 'S'||authrzing_prov_id end as varchar2(35)) AS authrzing_prov_map_id,
        cast(   case when BILLING_PROV_ID is null then null else 'S'||BILLING_PROV_ID end as varchar2(35)) AS BILLING_PROV_MAP_ID,
        cast(   case when REFERRING_PROV_ID is null then null else 'S'||REFERRING_PROV_ID end as varchar2(35)) AS REFERRING_PROV_MAP_ID,
        cast(   case when PROC_PERF_PROV_ID is null then null else 'S'|| PROC_PERF_PROV_ID end as varchar2(35)) AS PROC_PERF_PROV_MAP_ID,
        p.abnormal_yn,
        ls.name AS lab_status,
        os.name AS order_status,
        p.quantity,
        p.future_or_stand,
        jitter_date(p.standing_exp_date, jitter, mindate, maxdate) AS standing_exp_date_jittered,
        p.standing_occurs ,
        p.stand_orig_occur ,
        rs.name AS radiology_status,
        jitter_date(p.proc_bgn_time, jitter, mindate, maxdate) AS proc_bgn_time_jittered,
        jitter_date(p.proc_end_time, jitter, mindate, maxdate) AS proc_end_time_jittered,
        jitter_date(p.order_inst, jitter, mindate, maxdate) AS order_inst_jittered,
        (select ps.name from order_proc_3 p3 join zc_prov_status ps on p3.prov_status_c = ps.prov_status_c where p3.order_id=p.order_proc_id ) AS prov_status,
        p.stand_interval ,
        di.name AS discrete_interval ,
        jitter_date(p.instantiated_time, jitter, mindate, maxdate) AS instantiated_time_jittered,
        jitter_date(p.order_time, jitter, mindate, maxdate) AS order_time_jittered,
        jitter_date(p.result_time, jitter, mindate, maxdate) AS result_time_jittered,
        jitter_date(p.proc_start_time, jitter, mindate, maxdate) AS proc_start_time_jittered,
        jitter_date(p.proc_end_time, jitter, mindate, maxdate) AS proc_end_time_jittered,
        p.problem_list_id ,
        pc.name proc_pat_class,
        jitter_date(p.proc_date, jitter, mindate, maxdate) AS proc_date_jittered ,
        cast (case when  p.chng_order_proc_id is null then null else ( cast (p.chng_order_proc_id as number)+offset_order_id)  end as number) AS chng_order_proc_id_coded ,
       (select jitter_date(p2.last_stand_perf_dt, jitter, mindate, maxdate) from order_proc_2 p2 where p2.order_proc_id=p.order_proc_id) AS last_stand_perf_dt_jittered,
       (select jitter_date(p2.last_stand_perf_tm, jitter, mindate, maxdate) from order_proc_2 p2 where p2.order_proc_id=p.order_proc_id) AS last_stand_perf_tm_jittered,
       cast ((select   case when p2.parent_ce_order_id is null then null else p2.parent_ce_order_id+offset_order_id end   from order_proc_2 p2 where p2.order_proc_id=p.order_proc_id) as number) AS parent_ce_order_id_coded,
       (select   om.name from order_proc_3 p3 join  zc_ordering_mode om on p3.ordering_mode_c = om.ordering_mode_c where p3.order_id=p.order_proc_id) AS ordering_mode,
      'CLARITY_SHC' as data_source
    from  order_proc p  
    inner join codebook  on codebook.pat_id=p.pat_id
    left outer join      zc_order_type ot on p.order_type_c = ot.order_type_c
    left outer join      zc_order_class oc on p.order_class_c = oc.order_class_c
    left outer join      zc_lab_status ls on p.lab_status_c = ls.lab_status_c
    left outer join      zc_order_status os on p.order_status_c = os.order_status_c
    left outer join      zc_radiology_sts rs on p.radiology_status_c = rs.radiology_status_c
    left outer join      zc_pat_class pc on p.proc_pat_class_c = pc.adt_pat_class_c
    left outer join      zc_discrete_interv di on p.discrete_interval = di.discrete_interv_c     
    WHERE ordering_date is not null
    AND  ordering_date+jitter >= mindate
    AND  ordering_date+jitter <= maxdate

