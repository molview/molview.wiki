[KISS principle]: http://en.wikipedia.org/wiki/KISS_principle
[reaction dynamics]: http://goldbook.iupac.org/R05170.html
[molecular graphics]: http://goldbook.iupac.org/MT06970.html
[molecular modeling]: http://goldbook.iupac.org/MT06971.html
[molecular spectra]: http://goldbook.iupac.org/M03999.html
[computational chemistry]: http://goldbook.iupac.org/CT06952.html
[material design]: http://www.google.com/design/spec/material-design/

# Ideology
Over the past year a lot of features have been added to MolView. This has caused
the core to get messed up over time. The MolView 3 core will be rewritten entirely
focused on providing an clean API for add-ons so that all actual tools can be
developed independently from the core. This will hopefully make the core more
durable and scalable. It will also enable other programmers and tinkerers to
develop their own add-ons. Just like the [KISS principle], MolView 3 is pointed
at avoiding unnecessary confusion or complexity.

## Purpose
I believe that in order to rethink the architecture I first have to redefine the
purpose of MolView. Moreover because this has never really been defined properly.

I'd like to think of MolView as a program for everyone to explore data from
experts. It's totally up to you how to use it. I want to bring chemistry and
biology to life by displaying serious data in a very user friendly way.
MolView is intended for, as its name suggests, viewing (and not reading) data
related to molecules. In MolView 2.x you can also construct molecules yourself
by drawing the structural formula (drug design) Future versions of MolView might
also contain tools to model and display [reaction dynamics]. To bring all these
features to the user MolView requires a bit of [computational chemistry].
I expect that this subject will be of more importance in the future.

Thus MolView has three main fields of interest:

1. [Molecular graphics]: enable the user to explore complex data in an intuitive way
2. [Molecular modeling]: enable the user to perform complex molecular modeling easily
3. [Computational chemistry]: enable the user to use computational chemistry without
    having to face its complexity (mainly trough molecular graphics and molecular modeling)

This does not mean that MolView is strictly limited to these fields although they
are the primary focus. MolView 2.x for example also contains a tool for viewing
[molecular spectra], a very valuable feature I'd really like to retain in MolView 3.

## Design
As MolView 3 will also have a redesigned user interface. The main reason for this
is scalability. The current design is not bad at all but it does not provide much
extra space for new tools. The new design will be focused on solving this problem.
The [[User Interface|MolView3-draft-user-interface]] chapter contains information
about which elements and layouts will be used. The [Material Design] guidelines
are to be used as inspiration for the user interface design. MolView adds a few
other design and user experience rules:

1. **Animations:** while Material Design focuses on animations to make the user
    interface more understandable, MolView focuses on responsiveness and usability
    as the MolView 3 user interface will be designed for frequent usage. Therefore
    animations will be reduced to a minimal or even left out in MolView as they
    slow down the user experience.
2. **Color:** the design of MolView has evolved from a very dark
    design over a year ago to a much lighter design right now. This trend will
    be continued in MolView 3. While shades of white will be used for background
    colors and shades of black for foreground colors, bright colors like red for
    danger, yellow for warnings, green for success and blue for links should only
    be used to apply meaning to the user interface. Therefore there will be no
    primary color in the user interface like orange in older versions of MolView.
3. **Transparency:** MolView 3 will only use transparency for one purpose:
    uniting different superposed user interface components so that the user
    does not get the feeling of leaving one part of the application for another.
    This composition should only be applied if the different components do clearly
    have something in common like a dialog and the default application view.
4. **Hover effects:** hover effects are commonly left out in modern designs as they
    do not work on touch devices. But even so, MolView will still be using it as
    it provides feedback for users with a mouse pointer. In contrast to many
    application which do use hover effects, hover styles in MolView will be
    clearly visible so that they can truly enhance the comprehensibility
    of the users interface.
5. **Borders and shadows:** borders and shadows are used to separate different
    user interface elements. Until now, borders have been used more because they
    provide a crisp and flat separation whereas shadows can make the application
    appear more blurry. In MolView 3, shadows will be used more extensively
    in order to add emphasis to focused or top-level elements (combined with transparency)
    Borders, and more preferably color contrast, will continue to be used as
    separation between user interface elements. A shadow should have a slightly
    different hue than the surrounding colors while a border should be colored
    with a strongly deviating hue.
6. **Touch gestures:** while touch gestures are certainly useful, they should only
    be used when their presence is obvious like for rotating a 3D model. This way
    the gap between touch devices and non-touch devices is smaller. It will also
    force the design to contain clear buttons for all actions. MolView aims to
    use the same user interface design principles across all devices.
