# textgrid-overlap-remover
This repository provides a Python script, distributed as a Jupyter/Google Colab notebook, designed to remove annotations of overlapping segments from TextGrid files.

Overlap can degrade forced-alignment quality and can also affect acoustic measurements of target segments. To improve alignment accuracy and the reliability of subsequent acoustic analyses, overlapping segments, whether caused by concurrent speech or other interfering sounds, can be excluded.

The script operates by clearing the annotations of intervals that temporally overlap with marked overlap segments. Once these annotations are removed, the affected intervals are automatically ignored during forced alignment and, therefore, from subsequent acoustic parameter extraction.

Prior to running the script, users are expected to create a dedicated tier for overlap annotation in the TextGrid files. Overlapping intervals should be annotated on this tier so that they are temporally contained within the target segments to be excluded. For batch annotation, the use of ELAN’s “Create annotations from overlaps” function is recommended.
