
                            <div class="col-md-8 col-sm-12  col-6 ">

                                <p><strong></strong> Reajuste</p>
                                <select formControlName="reajuste" class="form-select form-select-sm mb-3"
                                  aria-label="Large select example">
                               
                                  <option value="reajusteVIPC" formControlName="reajuste" class="form-select ">reajuste V.IPC</option>
                                  <option value="reajusteUTM" formControlName="reajuste" class="form-select ">reajuste UTM</option>
                                 
                                </select>

                              </div>

                              <div *ngIf="formReajustesmodal.value?.reajuste === 'reajusteVIPC'"  >
                                <label for="VIPC"> Valor IPC</label>
                                <input type="text"  id="VIPC" formControlName="VIPCreajuste" class="form-control">
                                <br>
                                <label for="VIPC">Peso Oro</label>
                                <input type="number"  id="pesoOro" formControlName="pesoOro" class="form-control">
                                <br>
                              </div>

                              <div *ngIf="formReajustesmodal.value?.reajuste === 'reajusteUTM'"  >
                                <label for="RUTM"> Valor    U.T.M</label>
                                <input type="number"  id="RUTM" formControlName="RUTM" class="form-control">
                                <br>
                           
                              </div>