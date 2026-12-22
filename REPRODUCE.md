# How this repository was made

Built by Lexifina's kifleet scripts. paclii_wb.py reads PacLII's Kiribati case law (Court of Appeal, High Court, Magistrates' Courts and the law reports) from Internet Archive copies, at the archive's machine-wide pace; a capture that is a challenge page is skipped for another capture of the same page. publish.py writes one file and one commit per decision in decision-date order, dated noon local time on the day decided (Decided:), with Source-copy naming the archived copy. No OCR, no model calls. For anything that matters, read the original.
