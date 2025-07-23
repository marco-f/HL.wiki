<div class="card" style="background:#101010">
        <h3 data-en="Supported File Types and Behaviors" data-it="Tipi di file e comportamenti supportati"></h3>
        <table>
                <thead>
                        <tr>
                                <th data-en="File Type" data-it="Tipo di file"></th>
                                <th data-en="Behavior" data-it="Comportamento"></th>
                        </tr>
                </thead>
                <tbody>
                        <tr>
                                <td><code>.png</code>, <code>.jpg</code>, <code>.jpeg</code></td>
                                <td data-en="Loaded as raster image, inserted via IMAGE(...)" data-it="Caricati come immagini raster, inseriti tramite IMAGE(...)"></td>
                        </tr>
                        <tr>
                                <td><code>.svg</code></td>
                                <td data-en="Parsed to extract path data and injected as POLYLINE(...)" data-it="Analizzati per estrarre i dati path e iniettati come POLYLINE(...)"></td>
                        </tr>
                        <tr>
                                <td><code>.dxf</code></td>
                                <td data-en="Converted into path format via internal helper and injected as POLYLINE(...)" data-it="Convertiti in formato path tramite helper interno e iniettati come POLYLINE(...)"></td>
                        </tr>
                        <tr>
                                <td><code>.gcode</code>, <code>.nc</code></td>
                                <td data-en="GCode parsed and streamed to the backend processor" data-it="GCode analizzato e inviato al processore backend"></td>
                        </tr>
                </tbody>
        </table>

        <blockquote><br>
                <p data-en="Notes:" data-it="Note:"></p>
                <ul style="list-style-type: disc;">
                        <li style="text-align:left" data-en="Drag-over adds a visual highlight on the canvas." data-it="Il trascinamento evidenzia la tela visivamente."></li>
                        <li style="text-align:left" data-en="All imported content is inserted at a default size and position unless modified in the editor." data-it="Tutti i contenuti importati vengono inseriti con dimensioni e posizione predefinite a meno che non vengano modificati nell'editor."></li>
                        <li style="text-align:left" data-en="Raster images are automatically assigned IMAGE(size=100, gamma=0, x=10, y=10, flip='') and are ready for .gcode() export." data-it="Le immagini raster ricevono automaticamente IMAGE(size=100, gamma=0, x=10, y=10, flip='') e sono pronte per l’esportazione in .gcode()."></li>
                        <li style="text-align:left" data-en="SVG paths are normalized and merged prior to injection to ensure clean conversion." data-it="I tracciati SVG vengono normalizzati e uniti prima dell'iniezione per garantire una conversione pulita."></li>
                </ul>
        </blockquote>

        <h2 data-en="Keyboard Shortcuts" data-it="Scorciatoie da tastiera"></h2>
        <h3 data-en="General Shortcuts" data-it="Scorciatoie generali"></h3>
        <table >
                <thead>
                        <tr>
                                <th data-en="Shortcut" data-it="Scorciatoia"></th>
                                <th data-en="Action" data-it="Azione"></th>
                        </tr>
                </thead>
                <tbody style="padding:5px">
                        <tr style="padding:5px !important">
                                <td><code>Ctrl + Delete</code></td>
                                <td data-en="Clear the canvas and remove any loaded image" data-it="Cancella la tela e rimuove qualsiasi immagine caricata"></td>
                        </tr>
                        <tr>
                                <td><code>Ctrl + I</code></td>
                                <td data-en="Open the file input dialog for importing" data-it="Apri il selettore di file per l'importazione"></td>
                        </tr>
                        <tr>
                                <td><code>Ctrl + +</code></td>
                                <td data-en="Zoom in (decrease zoom level)" data-it="Zoom avanti (riduce il livello di zoom)"></td>
                        </tr>
                        <tr>
                                <td><code>Ctrl + -</code></td>
                                <td data-en="Zoom out (increase zoom level)" data-it="Zoom indietro (aumenta il livello di zoom)"></td>
                        </tr>
                        <tr>
                                <td><code>Ctrl + R</code></td>
                                <td data-en="Reset zoom to 100%" data-it="Ripristina lo zoom al 100%"></td>
                        </tr>
                        <tr>
                                <td><code>Ctrl + M</code></td>
                                <td data-en="Reset the camera position (3D view)" data-it="Reimposta la posizione della camera (vista 3D)"></td>
                        </tr>
                        <tr>
                                <td><code>Ctrl + G</code></td>
                                <td data-en="Remove all interactive guides from canvas" data-it="Rimuove tutte le guide interattive dalla tela"></td>
                        </tr>
                </tbody>
        </table>

        <blockquote>
                <p data-en="Ctrl + I triggers a hidden file input, allowing users to import external files into the editor. Supported formats include:" data-it="Ctrl + I attiva un input nascosto, consentendo l'importazione di file esterni nell'editor. Formati supportati:"></p>
                <ul style="list-style-type: disc;">
                        <li style="text-align:left" data-en=".png, .jpg, .jpeg: loaded as raster images via IMAGE()" data-it=".png, .jpg, .jpeg: caricati come immagini raster tramite IMAGE()"></li>
                        <li style="text-align:left" data-en=".svg: parsed into vector paths and injected as POLYLINE(...)" data-it=".svg: convertiti in tracciati vettoriali e iniettati come POLYLINE(...)"></li>
                        <li style="text-align:left" data-en=".dxf: converted to SVG-like paths and injected as POLYLINE(...)" data-it=".dxf: convertiti in tracciati SVG-like e iniettati come POLYLINE(...)"></li>
                        <li style="text-align:left" data-en=".gcode, .nc: processed directly as GCode and streamed to the machine" data-it=".gcode, .nc: processati direttamente come GCode e inviati alla macchina"></li>
                </ul>
        </blockquote>

        <h3 data-en="Drawing Tools" data-it="Strumenti di disegno"></h3>
        <table>
                <thead>
                        <tr>
                                <th data-en="Shortcut" data-it="Scorciatoia"></th>
                                <th data-en="Tool/Action" data-it="Strumento/Azione"></th>
                        </tr>
                </thead>
                <tbody>
                        <tr>
                                <td><code>Alt + A</code></td>
                                <td data-en="Activate Polyline drawing mode" data-it="Attiva la modalità disegno polilinea"></td>
                        </tr>
                        <tr>
                                <td><code>Alt + S</code></td>
                                <td data-en="Insert a default polygon (20 segments)" data-it="Inserisce un poligono predefinito (20 segmenti)"></td>
                        </tr>
                        <tr>
                                <td><code>Alt + D</code></td>
                                <td data-en="Insert default text using 'roboto_b' font" data-it="Inserisce testo predefinito con font 'roboto_b'"></td>
                        </tr>
                </tbody>
        </table>

        <h3 data-en="Polyline Tool Shortcuts" data-it="Scorciatoie Polilinea"></h3>
        <p data-en="These shortcuts are active only while Polyline mode is active:" data-it="Queste scorciatoie sono attive solo quando è attiva la modalità Polilinea:"></p>
        <table>
                <thead>
                        <tr>
                                <th data-en="Shortcut" data-it="Scorciatoia"></th>
                                <th data-en="Action" data-it="Azione"></th>
                        </tr>
                </thead>
                <tbody>
                        <tr>
                                <td><code>Shift + Escape</code></td>
                                <td data-en="Exit Polyline mode" data-it="Esce dalla modalità Polilinea"></td>
                        </tr>
                        <tr>
                                <td><code>Shift + Delete</code></td>
                                <td data-en="Clear the current polyline path" data-it="Cancella il tracciato corrente della polilinea"></td>
                        </tr>
                        <tr>
                                <td><code>Shift + U</code></td>
                                <td data-en="Undo the last point or action" data-it="Annulla l'ultimo punto o azione"></td>
                        </tr>
                        <tr>
                                <td><code>Shift + R</code></td>
                                <td data-en="Redo the last undone action" data-it="Ripeti l’ultima azione annullata"></td>
                        </tr>
                        <tr>
                                <td><code>Shift + A</code></td>
                                <td data-en="Add a copy of the selected point" data-it="Aggiunge una copia del punto selezionato"></td>
                        </tr>
                        <tr>
                                <td><code>Shift + D</code></td>
                                <td data-en="Delete the currently selected point" data-it="Elimina il punto selezionato"></td>
                        </tr>
                        <tr>
                                <td><code>Shift + Q</code></td>
                                <td data-en="Convert selected quadratic point to cubic" data-it="Converte il punto quadratico selezionato in cubico"></td>
                        </tr>
                </tbody>
        </table>
        <blockquote>
                <p data-en="Tip: Redo/Undo operations are managed by an internal history stack specific to Polyline editing." data-it="Suggerimento: le operazioni di Annulla/Ripeti sono gestite da uno stack di cronologia interno alla modalità Polilinea."></p>
        </blockquote>
</div>