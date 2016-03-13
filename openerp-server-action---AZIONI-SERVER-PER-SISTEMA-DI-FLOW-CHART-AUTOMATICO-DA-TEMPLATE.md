AZIONI SERVER PER SISTEMA DI FLOW CHART AUTOMATICO DA TEMPLATE
inserire un messaggio di allerta prima di procedere:
<button  name="button_process" string="Proceed" confirm="Do you want to proceed?" type="object" class="oe_highlight"/>


per fare i test inserire un pulsante nella form task: 
<button name="xxxx numero azione" string="test scrittura" type="action"/>

azione eredita childs dalle task del progetto template
# si parte a monte con una query che deve estrarre tutte le task che hanno un determinato id 
# progetto project_id. probabilmente è un filtro da utilizzare nelle azioni programmata da 
# cui si richiama questa azione server

#campi su cui si lavora:
# x_child_ids 
# contiene il campo relazione con l'ID della task a valle. si utilizza per 
# generare il diagramma di flusso

# x_child_ids_template 
# contiene l'ID per ricostruire un diagramma di flusso che replica la 
# struttura di base stabilita nel template nel quale x_child_ids_template e 
# x_child_ids contengono lo stesso valore


# project_id
# il progetto della task

###############################################################################

active_id = context.get('active_id')

#prepara la variabile list - solo per debug:
# list=[]

# definisce l'oggetto su cui lavorare. self fa riferimento alla tabella corrente. noi siamo nella project.task. l'id da cercare è object.id corrente:
projectask_obj=self.browse(cr,uid,object.id,context=context)
#####################

#scrive l'array nella variabile list, ma lo si usa solo per debug:
#list += [x.id for x in projectask_obj.child_ids]
#ripete l'operazione di costruzione dell'array con metodo diverso. imposta la variabile testo:
testo = []

##########################################
# ciclo for: 

# per ogni id figlio nella sequenza flowchart, indicato nel campo many2many x_child_ids_template del record 
# corrente della project.task
for x in projectask_obj.x_child_ids:

  # costruisce il testo array (solo per debug):
  # testo = [testo] + [x.id] 
  ###################### 
   
  # cerca nella tabella project.task l'ID della la task che contiene due valori: 
  # 1) l'id di sequenza x_child_ids_template appena estratto (in ogni sottoinsieme di progetto è univoco)
  # 2) l'id di progetto project_id che sarà: object. project_id 


  idT = object.project_id.id # object.project_id è il campo many2one indicante il progetto genitore della task

  #####################################
  projectask0= self.search(cr, uid, [('x_child_ids_template', '=', x.id), ('project_id','=', idT)], context=context)
  # risultato: projectask0 = [9601, 9602, 9603, 9604, 9605, 9606, 9607, 9608, 9609, 9610, 9611, 9612, 9613, 9614, 9615, 9616]
  # ma nel nostro caso, si troverà sempre un solo valore in quanto il campo x_child_ids_template in ogni sottoinsieme project_id è univoco
  #####################################

  #se il record esiste, abbiamo un array con ID singolo di record da modificare:
  if projectask0:

   ######################################################################################################  
  
    projectask1 = self.read(cr, uid, projectask0,['name', 'id'])

   ######################################################################################################

    
    #definisce l'oggetto in cui scrivere che è il record corrente dell'object.id iniziale
    projectask_obj2 = self.pool.get('project.task')

    # scrive l'id della task individuata nel campo del record corrente object. x_child_ids:
    
    # prepara il contenuto delle variabili vals (valori da inserire) e ids (id su cui scrivere):
    
    # OK funziona: vals = {'x_child_ids':[(4, projectask1[0]['id'])]}

    ######################################################################################################
    ids=object.id ## che è anche = projectask_obj.id

    # elimina il link alla task template:
    vals = {'x_child_ids':[(3, x.id)]}
    projectask_obj2.write(cr, uid, ids, vals, context=context)

    # aggiunge il nuovo link alla task del progetto
    vals = {'x_child_ids':[(4, projectask1[0]['id'])]}    
    # vals = {'description': projectask1[0]['id']}    
    projectask_obj2.write(cr, uid, ids, vals, context=context)

