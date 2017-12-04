# Component Hierarchy

## Functional Component Hierarchy
* `Root`
    * `App`
        * `Navbar` (does not display on splash page)
        * `MainPage`
        * `Footer`

## Splash/Login
* `SplashContainer` + `Splash`
    * `SessionFormHolder`
        * `LoginFormContainer` + `SignUpFormContainer` + `SessionForm`

## NavBar
* `SessionInformationContainer` + `SessionInformation` 

## Musical Score
* `MainPageContainer' + `MainPage`
    * `SearchContainer`
    * `AnalysisBoxContainer` + `AnalysisBox`
    * `RenderScoreContainer` + `RenderScore`
        
## Virtual Piano 
* `VirtualPianoContainer` + `VirtualPiano`
   * `PlaybackButtons`
   * `PianoLayoutContainer` + `PianoLayout`

## Footer
* `Footer`