Oracle Constraints ermitteln:

    select
        a.owner||'.'||a.table_name "Referenced Table",
        b.owner||'.'||b.table_name "Referenced by",
        b.constraint_name "Foreign Key"
    from
        all_constraints a,
        all_constraints b 
    where 
        b.constraint_type = 'R'
        and a.constraint_name = b.r_constraint_name 
        and b.table_name='VERTRAG_NEHMER'
    order by
        a.owner||'.'||a.table_name
    ;

    select
        table_name, constraint_name, status, owner
    from
        all_constraints
    where
        r_owner = 'DIBA'
        and constraint_type = 'R'
        and r_constraint_name in
        (
            select
                constraint_name from all_constraints
            where
                constraint_type in ('P', 'U')
                and table_name = 'VERTRAG_NEHMER'
                and owner = 'DIBA'
        )
    order by
        table_name, constraint_name
    ;
