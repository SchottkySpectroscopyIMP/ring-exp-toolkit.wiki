Enjoy with the [_summer school life of Bob_](https://github.com/SchottkySpectroscopyIMP/ring-exp-toolkit/wiki/Ion-Identification)? Let's continue!

As an enthusiastic student, Bob thought it was unintuitive to comparing the ion peak in the spectrum with the list of the predicted ions. Then a GUI has been established for ion identification.

![pic](https://raw.githubusercontent.com/SchottkySpectroscopyIMP/ring-exp-toolkit/master/wiki-img/IID-GUI.png)

To start your work with GUI, just input the parameters (`center frequency` and `span`) in the spectrum, lock the parameters with the checkbox `File Load`, and click your `LISE++` file.

An estimated spectrum is embedded at the top of the GUI. When your mouse hovers over a special peak, the information of the predicted ion will be displayed at the bottom of the GUI as a state message.

Detailed information of all predicted ions is listed below the spectrum. Ions can be sorted by an arbitrary column in the list.
Searching for the ion is also available. Formats as **AElementQ (3H1), AElement (3H), ElementQ (H1), A (3), Element (H), Q (1+)** are supported. 
If the input ion is invalid in the list, the result will show the ion with the highest magnitude in the spectrum instead.

The calibrating methods of the spectrum:
- calibrating with the same Bρ
- calibrating with the peak position of a special ion

This version of ion identification is designed for the Isochronous Mass Spectrometry (IMS) mode of the Schottky experiment.
The next version will include the Schottky Mass Spectrometry (SMS) mode. 
Bob has a lot things to do next... 