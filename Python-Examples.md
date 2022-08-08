### Copy input mesh to output mesh adding one or more element variables
```
#!/usr/bin/env python
import exodus

exofileIN = '8-block.g'
exofileOUT = 'out.exo'
 
with exodus.exodus(exofileIN,array_type='numpy') as exoIN:
    with exoIN.copy(exofileOUT) as exoOUT: # Copy mesh portion, not transient

        # Get number of element variables on the input mesh...
        evar_names = exoIN.get_element_variable_names()
        num_evars = len(evar_names)

        # Define number of output element variables. (1 more than input)
        exoOUT.set_element_variable_number(num_evars + 1)

        # Now copy the transient portion of the input mesh to the output...
        # Would be nice to have a way to do this without going down to low levels...
        exodus.EXODUS_LIB.ex_copy_transient(exoIN.fileId, exoOUT.fileId)

        # This needs to be after the `ex_copy_transient` since that call will
        # copy the IN names to the OUT names.  At this point, can rename IN names,
        # or add OUT name(s)
        exoOUT.put_element_variable_name("new_evar", num_evars + 1)
```

### Add QA / Info records to a file (copy original to new, adding QA records)
```
#!/usr/bin/env python
"""
CopyTest routine for SEACAS exodus.py module
"""
import exodus

ORIG_PATH = "8-block.g"
COPY_PATH = ORIG_PATH[:-2] + '_copy.e'

with exodus.exodus(ORIG_PATH) as original:
    qa_recs = original.get_qa_records()

    with exodus.exodus(COPY_PATH, mode='w+') as exofile:
        QA = qa_recs + [("copy_script","0.1.2-3","20220801","12:34:56")]
        exofile.put_qa_records(QA)
        original.copy_file(exofile.fileId, include_transient=True)
```
### Scale the time on a database (modified in place, no copy)
```
#!/usr/bin/env python
import exodus

DATABASE_PATH = "8-block.e"

with exodus.exodus(DATABASE_PATH, mode='a', array_type='ctype') as EXO:
    print("Exodus file has title:", EXO.title())
    print("Exodus file has", EXO.num_dimensions(), "dimensions")
    print("Exodus file has", EXO.num_nodes(), "nodes")
    print("Exodus file has", EXO.num_elems(), "elements")
    print("Exodus file has", EXO.num_blks(), "blocks")
    print("Exodus file has", EXO.num_node_sets(), "node sets")
    print("Exodus file has", EXO.num_side_sets(), "side sets")
    print("Exodus file has", EXO.num_times(), "time steps")

    if EXO.num_times() > 0:
        TIMES = EXO.get_times()
        scale = 2.0
        offset = 10.0

        step = 1
        for time in TIMES:
            new_time = time * scale + offset
            print ("Time = {}, New_Time = {}, Step = {}".format(time, new_time, step))
            EXO.put_time(step, new_time)
            step += 1
```