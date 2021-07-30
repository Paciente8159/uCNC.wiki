# µCNC FAQ (Frequently Ask Questions)
These are a few Q&A that I think may be more common while using µCNC.

### Is µCNC safe to use?
  - In terms of collisions I think it's has safe has Grbl. Always wire the ESTOP input and it shuts down everything as soon as you press that button. Limit switches triggered with hard limits enabled also prevent unwanted axis crashes. In terms of quality of work v1.2.0 is (I believe) capable of deliver reliable results. In any case safety precautions should be implemented. Run the code in check mode to check for GCODE errors and incompatibilities. If still not confident, do a dry run on a scrap peace or in the air to see if everything looks ok. Then run your real job.

 