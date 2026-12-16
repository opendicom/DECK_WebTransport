# Sirius PACS

Sirius PACS is a new way to consume medical imaging on internet. 
The interoperability with preexisting DICOM PACS is limited to DICOM Store SCP 
through a specialized proxy, that we call PCS (Picture Communication System).

## PCS
- receives DICOM DIMSE communication locally
- parses DICM SOP files into DECK file system
- compresses imaging series pixels
- de-identifies images to be stored
- feeds up inventories
- interoperates with PIX/PDM capable RIS (for instance Sirius RIS)
- forwards images to lasting storage wherever locally or in the cloud

## PACS
Sirius PACS is no standard PACS, 
neither is interoperable with Standard DICOM DIMSE viewers. 
Sirius PACS is an all-in-one system for storage, data mining, distribution and visualization.
It is designed starting from the specifications of modern web in order to offer the lowest latency 
in most challenging network conditions, such as for instance source communting (wifi/3,4,5G or satelite).
This implies streaming and datagram management over UDP. Unlike the traditionnal TCP REST option, QUIC allows this.
DICOM part 10 and DICOMweb are built on composite files. Sirius PACS concentrates on entities of information (IE) of
the DICOM model, and in particular to the Series one, which is key to our whole system.

## Goals
- first: complex large imaging study diagnostic from high quality cell phone, tablet 
or any device connected by air (5G/satelite/Wifi). 
This is a challenging goal. 
To pass it, the viewing conditions need to be similar to a local workstation, with almost no latency 
between a command by the radiologist and the visualization of the corresponding frames. 
The metrics for the evaluation is the number of datagrams necessary to perform a diagnostic visualization.

- second: this metrics observable from the server, the client, and any router in between 
will demonstrate Sirius PACS to be the most savvy and reactive DICOM viewer.

- third: as a corollary, our DECK representation of DICOM datasets and transport of selected attributes 
will also improve greatly the speed of learning of Artificial Intelligence models.

- fourth: as a second corollary, the deployment of Sirius PACS in the cloud will be cheaper, since:
   - compression is performed locally in the PCS
   - discrete access to attributes avoids unnecessary readings
   - almost real time streaming aborts unnecessary downloads
   - QUIC supports network source shifting without restarting operations.

---

Though this project is born in spanish-speaking countries, contributions shall be written in english,
to facilitate a broader international collaboration.
